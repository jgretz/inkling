---
id: ac20eaf6-8537-471e-8d29-1f70bda1874a
subject: "Voice anchors: resolveAnchor vs resolvePassage and anchor-based identity"
basis: ["pr#18", "pr#21", "commit:956d716", "test:packages/voice/tests/anchor.test.ts", "test:packages/voice/tests/suppress.test.ts"]
verified_at: 2026-12-01
anchors: ["packages/voice/src/anchor.ts", "packages/voice/src/suppress.ts"]
---

# Voice anchors

A quote such as an em dash can occur many times in one document, and
resolution always finds some best-scoring candidate. Exact-range match after
resolving is therefore not identity: once text shifts, a dismissal can jump to
the wrong occurrence. Identity needs the landing's context agreement to clear a
floor.

`anchor.ts` exposes three functions, each a different question:

- `resolveAnchor`: where is this quote now, however poorly it scores.
- `resolvePassage`: is this the same passage; refuses below
  `MIN_CONTEXT_AGREEMENT` (0.5). Suppressions use this.
- `resolveAnchorScored`: the range plus its agreement, for a caller wanting its
  own threshold; use the exported `MIN_CONTEXT_AGREEMENT` rather than inventing
  one.

The floor was added as a sibling function rather than folded into
`resolveAnchor`, because existing callers rely on its permissive "find the
quote wherever it is" contract. When a fix could change an existing function's
contract or add a sibling, and current callers need the permissive behavior,
add the sibling. All scoring lives in `anchor.ts`; `suppress.ts` does not
re-derive it.
