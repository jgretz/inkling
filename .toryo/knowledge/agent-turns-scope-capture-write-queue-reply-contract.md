---
id: 05cd5cac-eca0-44c2-aa4c-54d2938ac9ff
subject: "Agent turns: scope capture, write queue, reply contract, authorization and interrupted turns"
basis: ["pr#10", "pr#11", "pr#13", "commit:f38cf29", "doc:docs/agent.md", "doc:docs/turn-taking.md"]
verified_at: 2026-12-01
anchors: ["apps/desk/src/lib/use-workspace.ts", "apps/desk/src/lib/workspace-state.ts", "apps/desk/src/lib/reply.ts", "apps/desk/src/lib/pointer.ts", "apps/desk/src/lib/turn.ts", "apps/desk/src/lib/conversations.ts", "apps/desk/src/components/chat/ChatPanel.tsx", "docs/agent.md"]
---

# Agent turns

## Every async result carries its scope

inkling has fixed one bug class three times: a save landing after a document
switch, a revision shown under another document's name, an agent edit landing
in whatever file was open when the reply arrived. Default for any new async
path in `apps/desk` (request, stream callback, timer, refresh): capture the
scope (document path, conversation id, vault) at start and apply the result
only if it still matches on arrival. Reducer actions already carry `path`.

## One write queue per file

Autosave (`save`) and an agent edit landing (`land`) are two writers of one
file. Both go through the serialized `enqueue` in `use-workspace.ts`, and
guards read `openRef.current` inside the queued closure, not at call time.
Without the queue, an in-flight autosave could finish after a landing with the
older draft while the buffer was already marked clean. `land` refuses when the
turn's target path is not the open document.

## Authorization is captured at send

Whose turn it is derives from where focus last was (`deriveMode`), with a pin
overriding it. The composer does not count as a writer region: typing a
question while the caret was last in the document still asks before an edit
lands. `authorized` is read once when the turn is sent and threaded through;
re-deriving it on arrival would race with focus changes.

## Structured replies are a prose contract

A held toryo session's turn frame has no structured-output channel, so
`outputSchema` is unavailable. The prompt asks for one fenced ```` ```inkling ````
JSON block; `reply.ts` validates on arrival and refuses rather than guesses
(wrong shape, `made` on an unauthorized turn, more than one block, quote not
found exactly once). A streaming filter holds text back from the fence so the
JSON never reaches the screen. Use this pattern for any future structured output.

The exact-once quote rule lives in `locate()` in `pointer.ts`, returning a
`Miss` code; callers map the code to their own wording because the message
surfaces differ. Pointers are never persisted: they are rebuilt from the stored
raw answer and turn snapshot on every read, and a quote that no longer resolves
yields prose with no pointer.

## Interrupted turns

A turn in flight when the window closed is marked `interrupted` because toryo's
held-session event stream has no backlog to replay. The fix is on toryo's side:
a monotonic `seq` on frames, `sessionEvents(sessionId, {after})`, and a
drain-then-subscribe handshake under a per-session lock (the AgentsDock shape,
library document 143b10cd-935f-4db1-8342-1a38dfe5a395). inkling would then store
the last `seq` on the turn row and resume a `pending` turn. Until then,
`interrupted` is the correct degradation.
