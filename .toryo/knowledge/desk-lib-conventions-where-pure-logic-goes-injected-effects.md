---
id: 30632eee-03b7-40e8-874d-8b3064b71109
subject: "Desk lib conventions: where pure logic goes, injected effects, live draft over sources"
basis: ["pr#5", "pr#7", "pr#12", "pr#14", "pr#15", "pr#19", "pr#20", "commit:c667514", "commit:133b072"]
verified_at: 2026-12-01
anchors: ["apps/desk/src/lib/link-paste.ts", "apps/desk/src/lib/ask-first.ts", "apps/desk/src/lib/references.ts", "apps/desk/src/lib/bridge.ts", "apps/desk/src/lib/voice-cascade.ts", "apps/desk/src/lib/use-workspace.ts", "apps/desk/src/lib/rich-text.tsx", "apps/desk/src/components/preview/DocMarkdown.tsx", "packages/vault/src/templates.ts"]
---

# Desk lib conventions

## packages/vault or apps/desk/src/lib?

Pure logic with shared consumers and a concept `packages/vault` already models
(`Doc`, `Group`, `Frontmatter`) goes in `packages/vault`. Desk-only logic with
no existing model goes in `apps/desk/src/lib/` beside `references.ts`,
`export.ts` and `link-paste.ts`, rather than growing the shared package's model
for one consumer.

## Effects are injected, not mocked

bun's module-mock registry is global to a run, so tests answer effects by
handing them in. Hooks take a store (`ConversationStore`, `RevisionStore`,
`ReferenceStore`) whose type is declared in a pure module, not `bridge.ts`,
because `bridge.ts` imports `@tauri-apps/api` and cannot load without a webview;
`bridge.ts` builds the real one and `App.tsx` passes it in. Confirm-then-act
handlers live in `ask-first.ts` with the dialog as a `Confirm` parameter, and
resolve rather than reject (they fire from click handlers with nowhere to hand
an error). When a component has no tests, check whether extracting pure logic
plus an injected effect is cheaper than a render-and-mock test.

## The open document's draft beats `sources`

`workspace.sources` is the last vault scan, not the truth for what is open. Any
lookup over a set of paths (the voice.md cascade, frontmatter) substitutes the
live draft when a path is the open document, or editing a rule set has no
effect until the next scan. Template overrides are read from `sources` (no
second disk read).

## Smaller rules

- `.replace(pattern, userString)` with a non-literal string uses the function
  form (`() => title`); the string form interprets `$&` and `$'`.
- One markdown pipeline: `DocMarkdown` (react-markdown + remark-gfm) with an
  optional `components` map. Read uses it bare; rich-text copy passes
  `MAIL_COMPONENTS`, which strip `node` and `className` before inlining styles.
  A third consumer (PDF, say) adds an override map rather than new
  markdown-to-X logic.
- Per-kind frontmatter conventions live in the `extra` bag, not typed fields.
- Dispatching `docClosed` is a complete teardown of everything hung off a
  document, including a live agent session; closing paths rely on it.
- A shared callback whose payload is optional only because some callers cannot
  supply it is split per caller shape rather than widened with `?`.
