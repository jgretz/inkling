---
id: 8e2eb563-23bd-4f8d-a4fa-a1273674c6fe
subject: "Measuring prose-style and voice detectors: three-arm eval with a generic-advice control"
basis: ["doc:library 13e01911-34fb-45a7-a686-85e1c6f53ec0"]
verified_at: 2026-12-01
anchors: ["packages/voice/src/registry.ts"]
---

# Measuring prose guidance and detectors

inkling has never measured the effect size of its prose guidance or
`packages/voice`. The reusable design is the-less-ai-like-writing-skill's
`evals/` harness (library document 13e01911-34fb-45a7-a686-85e1c6f53ec0).

- **A generic-advice control arm, not only an empty prompt.** A long style
  instruction beating an empty prompt is a length effect. Their arms on a frozen
  10-draft corpus, scored 0-32: original 11.60, no guidance 9.43, generic
  copy-editing advice 9.10, the skill 5.10. The defensible margin is skill vs
  generic (4.00 points; 2.06 hits per 100 words after normalising for length,
  since skill revisions ran 249 words against 332).
- **Revise a frozen corpus rather than generate fresh.** Clean-context
  generation produces too little slop to measure. The Claude Code CLI's own
  system prompt contaminates every arm.
- **Measure the noise floor.** An identical re-run over a 6-revision subset
  flipped skill-vs-generic from +0.83 to -0.66, while the 90-revision headline
  moved 0.16. Small-sample deltas from this kind of harness are not signal.
- Gate on the skill-vs-generic delta, not skill-vs-original.
