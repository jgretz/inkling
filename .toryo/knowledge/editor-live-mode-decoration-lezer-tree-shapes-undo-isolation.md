---
id: c891573b-909d-4d7a-a019-1ed102e05dd2
subject: "Editor: Live mode decoration, lezer tree shapes, undo isolation and theme gotchas"
basis: ["pr#22", "pr#24", "pr#25", "pr#27", "commit:df3fed7", "commit:cba4a3e"]
verified_at: 2026-12-01
anchors: ["apps/desk/src/components/editor/live-marks.ts", "apps/desk/src/components/editor/live-widgets.ts", "apps/desk/src/components/editor/format.ts", "apps/desk/src/components/editor/format-inline.ts", "apps/desk/src/components/editor/theme.ts", "apps/desk/src/theme.css"]
---

# Editor: Live mode and formatting gotchas

## Lezer tree shapes (@lezer/markdown 1.7)

Inspect `syntaxTree` for the exact input before writing an inline command or
Live decoration; these shapes break naive logic:

- An inline link's `](` is two `LinkMark` nodes (`]` then `(`). `[t]()` is a
  Link with four `LinkMark` children and no `URL` child. Find a mark by its
  text, never by sibling position.
- `***x***` is `Emphasis` wrapping `StrongEmphasis`, not one node. An empty
  `**` pair yields no `StrongEmphasis`; `****` alone on a line is a
  `HorizontalRule`.
- Emphasis inside `InlineCode` never parses, so "no longer active after
  running" is not a valid removal test there.
- `[a](\nurl)` is one Link spanning a newline.

## Hiding markers

A construct whose hide ranges cross a line break is left raw as a whole.
Dropping only the line-crossing range leaves the `[` hidden and the syntax half
rendered. "Stays raw" tests assert the whole rendered text equals the doc, not a
substring, or the half-hidden case passes.

## Undo isolation

Every writer-initiated command transaction (format toolbar and shortcuts,
task-checkbox clicks) carries `isolateHistory.of('full')`. The risk is forward
joining: the next typed character (`input.type`, adjacent, under 500 ms) joins
the command's undo event, so one undo reverts both. A regression test must type
after the command; typing before it passes with the annotation removed.

## Theme composition

- The shared `.cm-line {padding: 0}` beats a same-specificity Live line class in
  a real browser. Name Live selectors compound (`.cm-line.cm-live-quote`).
  happy-dom cannot see this collision.
- A line decoration's inline `style` beats any theme rule, so two decorations on
  one line (quote + list) cannot both set one property inline. Each sets a CSS
  custom property (`--live-indent`) and theme selectors combine them with
  `calc()`. New box-model Live decorations should default to this pattern.
- The editor uses `--font-prose` from `theme.css` so editor and Read share a
  face and the 62ch measure; change the token, not `theme.ts`, to change the
  face. `.cm-content` max width is `calc(62ch + 3rem)` because it is border-box
  and the 3rem pays for the side padding.
