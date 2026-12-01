---
id: 7d84d36a-1840-4077-bef0-cca2142825bc
subject: "Agent panel and memory: tab mounting, context tab, no hidden carry-over"
basis: ["pr#16", "doc:docs/agent.md"]
verified_at: 2026-12-01
anchors: ["apps/desk/src/components/chat/ChatPanel.tsx", "apps/desk/src/components/chat/ContextStrip.tsx", "docs/agent.md"]
---

# Agent panel and memory

## Tabs unmount the inactive panel

`ChatPanel` renders one tab at a time (`tab === 'conversation' ? ... : ...`)
rather than hiding the inactive one. The transcript's `scrollIntoView` fires on
every message; kept mounted behind the Context tab it would scroll an invisible
subtree, the same bug class as an offscreen `scrollIntoView` dragging the whole
shell sideways. The scroll effect depends on `[messages, tab]` so returning to
the conversation re-scrolls to the tail. Any future tabbed panel wrapping an
auto-scrolling list should unmount the inactive tab.

The selected tab is not persisted; the panel always opens on the conversation.
Context entries are one flat list (`EntryRow`); grouping them by inheritance
level is still unbuilt.

## No ambient memory

"Memory across documents" is undecided in `docs/agent.md`, and
`autoPopulateMemory` is off. The research direction (library document
143b10cd-935f-4db1-8342-1a38dfe5a395, AgentsDock) fits rule 2: no implicit
carry-over between conversations. Any carry-over should be a visible, previewed
gesture that writes a vault file (a distilled note under `references/`, shown on
the Context tab as an ordinary entry). Anything relayed into a conversation that
the writer did not type gets its own card and is never styled as a writer
message.
