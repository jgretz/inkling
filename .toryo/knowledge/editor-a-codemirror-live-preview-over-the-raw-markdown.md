---
id: a80168bc-be8b-4f27-b1f6-613f36273797
subject: "Editor: a CodeMirror live preview over the raw markdown, anchored to source offsets, never normalised"
basis: ["pr#23", "pr#24", "pr#25", "pr#12", "commit:cba4a3e", "doc:apps/desk/src/lib/export.ts"]
verified_at: 2026-12-01
anchors: ["apps/desk/src/components/editor/EditorPanel.tsx", "apps/desk/src/components/editor/frontmatter-fold.ts", "apps/desk/src/lib/pointer.ts", "apps/desk/src/lib/export.ts", "packages/voice/src/types.ts"]
---

# Editor: a CodeMirror live preview over the raw markdown

Everything inkling does is anchored to offsets into the writer's raw markdown:
voice findings (`Finding.range`), chat pointers (`pointerAt`, `createAnchor`),
`Reveal` selections, the agent's point mark, and dismissals stored against
anchors. So any rendered or WYSIWYG mode stays a CodeMirror 6 live preview over
the source, as Live is: one `EditorView`, Live and Source swapped through a
`Compartment`, decorations over the lezer tree. Undo, caret and findings survive
a mode switch because the document never changes.

Rejected: round-trip editors (contentEditable + markdown-it/turndown, or
ProseMirror/Tiptap). They turn every offset into a mapping problem, and they
normalise the markdown (marker style, emphasis characters, spacing), which
dirties files, moves the text dismissals match on, and makes the detectors see
normalised text instead of what was typed. Tables and Mermaid widgets are the
expensive tail and are deferred.

The same "never normalise the writer's file" rule decides export: keeping
frontmatter exports the editor buffer verbatim, not a
`serializeDoc(parseDoc(source))` round trip, which would reorder `extra` keys
and reflow hand-typed YAML.

## CRLF: compute offsets against the editor's doc

CodeMirror's `EditorState` silently normalises CRLF and lone CR to LF. Nothing
in the vault does. An offset computed against the string read from disk is off
by one per preceding line break once used in the editor, and one past the LF
doc's length makes `EditorState.create` throw "Selection points outside of
document". Any code turning a source offset into an editor position (frontmatter
fold, opening caret, any new widget) computes it against
`state.doc.toString()`, never the raw source.
