---
id: 05325fe1-853d-4a60-937c-f60987ef548f
subject: "Editor: reveal path, hidden-in-Read mounting, findings and pointer marks"
basis: ["pr#4", "pr#11", "pr#23", "commit:af8c82e", "test:packages/voice/tests/timing.test.ts"]
verified_at: 2026-12-01
anchors: ["apps/desk/src/components/document/use-reveal.ts", "apps/desk/src/components/document/DocumentPanel.tsx", "apps/desk/src/components/editor/EditorPanel.tsx", "apps/desk/src/components/editor/findings-marks.ts", "apps/desk/src/components/editor/point-mark.ts", "apps/desk/src/lib/doc-mode.ts"]
---

# Editor: reveal, mounting and marks

## The view stays mounted in Read

`EditorPanel` is hidden (the `hidden` attribute, display:none) in Read, never
unmounted, so caret and undo history survive. Unmounting the view on a mode
switch would break everything below.

Consequences:

- Never focus or reveal on the editor directly. Every request to show a range
  goes through `useReveal().show()`, which leaves Read (back to the last
  editing mode) in the same React batch as the reveal, so the host is visible
  before the reveal effect scrolls and focuses. Focusing a display:none host is
  a silent no-op.
- In `EditorPanel` the `[hidden]` effect (blur on hide, `requestMeasure` on
  show) is declared before the reveal effect; effects run in declaration order.

## Reveal contract

`Reveal.seq` is honoured once per value; the effect must key on the counter, not
the request object. Pointer highlighting extended it with one optional field,
`mark?: boolean`: a chat pointer reveals with `mark: true` (a background tint,
`--color-point-mark`, distinct from the finding underline), a finding without.
Extend this contract with narrow optional fields rather than a second reveal
path.

## Findings live in a StateField

Findings sit in `findingsField`, not React state. React dispatches
`setFindings` after each `check()`; CodeMirror maps decorations and ranges
through every edit. Queries such as the hover tooltip read the field, so they
match the document on screen rather than the draft React last rendered. Running
`check()` on every keystroke without debounce is deliberate (about 1-3 ms at
5,760 words).
