---
id: f6346593-d678-4630-bf48-939c0fcf69ee
subject: "Voice detectors: tune on real prose, the new-detector checklist, regex limits"
basis: ["pr#21", "commit:c7701bb", "test:packages/voice/tests/word-boundaries.test.ts", "test:packages/voice/tests/package-purity.test.ts", "doc:packages/voice/README.md"]
verified_at: 2026-12-01
anchors: ["packages/voice/src/constants.ts", "packages/voice/src/registry.ts", "packages/voice/src/words.ts", "packages/voice/src/prose.ts", "packages/voice/src/types.ts", "packages/voice/tests/word-boundaries.test.ts", "packages/voice/tests/package-purity.test.ts", "apps/desk/src/lib/voice-rules.ts", "examples/vault/personal-readme.md"]
---

# Voice detectors

## Tune against real prose

Spec documents and invented samples never break the rules they were written
about, so tuning against them proves nothing. `examples/vault/personal-readme.md`
is genuine prose. It surfaced the spaced-hyphen detector (the writer's most
frequent unflagged marker), two rule-of-three false positives, and
negative-parallelism firing on ordinary concession. Re-run
`bun scripts/voice-report.ts` against real documents before trusting a default.

Regex detectors are calibration-sentence matchers, not validated detectors of
the underlying pattern (the-less-ai-like-writing-skill found its own examples
had been edited to fit its regexes; library document
13e01911-34fb-45a7-a686-85e1c6f53ec0). Whole-document judgments (metaphor
saturation, over-unified argument, unrelieved earnestness) do not belong in
`packages/voice`; if wanted, they are an LLM judge over the finished document.

## Adding a detector touches more than `src/detectors/`

The automatic-interpretation detector (commit c7701bb) changed `registry.ts`,
`constants.ts` `DEFAULT_DETECTORS`, `types.ts`, `check.ts`, `words.ts`,
`tests/registry.test.ts` `EXPECTED` and `tests/word-boundaries.test.ts`
`FIXTURES` (both registry-ordered), `apps/desk/src/lib/voice-rules.ts`
`RULE_LABELS` (pinned 1:1 to `DETECTORS` by `apps/desk/tests/voice-rules.test.ts`),
`apps/desk/src/lib/use-findings.ts`, `packages/voice/README.md`, and the
detector count in `docs/architecture.md`.

## Regex rules

- Every match must start and end on a word boundary;
  `word-boundaries.test.ts` sweeps all detectors, so a new one adds a fixture
  there rather than a one-off test.
- `matchPhrases` runs every `PhraseRule` entry independently, so alternative
  shapes of one pattern are one alternation, not separate entries, or a
  sentence matching both is double-counted.
- Detectors match the masked prose from `prose.ts` and map back with
  `findingAt()`/`toSourceOffset()`; never re-derive offsets.
- `Finding` has no severity on purpose; adding one is a schema change through
  suppressions and editor decorations.

## Purity guard

`package-purity.test.ts` checks the manifest and also scans source imports and
reserved globals. Both halves are needed: `node:fs` or `Bun.*` need no manifest
entry. Copy the two-pronged shape for any other pure-package guard.
