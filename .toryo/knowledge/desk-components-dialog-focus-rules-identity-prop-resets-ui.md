---
id: 4f026ab4-65cc-4b4a-b973-3cae75265350
subject: "Desk components: Dialog focus rules, identity-prop resets, UI state keying, library labels"
basis: ["pr#5", "pr#13", "pr#29", "commit:c1a77c1", "commit:85f9c93", "commit:fde905e", "test:apps/desk/tests/library-panel.test.tsx"]
verified_at: 2026-12-01
anchors: ["apps/desk/src/components/shell/Dialog.tsx", "apps/desk/src/components/shell/RevisionsPanel.tsx", "apps/desk/src/App.tsx", "apps/desk/src/components/findings/FindingsStrip.tsx", "apps/desk/src/components/library/GroupRow.tsx", "apps/desk/src/components/library/LibraryPanel.tsx"]
---

# Desk components

## Build modals on `Dialog`

`components/shell/Dialog.tsx` owns the `aria-modal` obligations (Tab trap,
Escape, outside-mousedown close, focus in on open and back on close).
`RevisionsPanel` and the library's `NameDialog`, `MoveDialog` and
`NewDocDialog` use it. `aria-modal` without trap, restore and escape is a lie to
keyboard users, so do not hand-roll another.

- Mark the first field `data-autofocus`, never React `autoFocus`: React focuses
  `autoFocus` during commit, before Dialog's mount effect, so Dialog would
  capture the field itself as the opener to return focus to.
- A dialog raised from a menu passes `returnFocus` (the menu's trigger), because
  the menu item holding focus is unmounted by close time.

## Reset identity-derived state during render

State derived from a clicked item resets synchronously during render when its
identity prop changes (`if (docPath !== shownFor) {...}` in `RevisionsPanel`),
not in an effect, or a stale revision is painted one click from Restore under
another document's name. `App.tsx` only shows revisions while a document is
open.

## Never put a sentinel into an open-domain key set

`FindingsStrip` keeps the Dismissed group's open state in its own boolean
(`dismissedOpen`), not as a `'dismissed'` string inside `openRules`, whose keys
are detector ids and could one day include that literal.

## Library labels are not group names

`GroupRow`'s `labelOf` shows a multi-segment tail for groups nested past
`MAX_DEPTH`, so it is a display string. Rename prefill and submit derive the
name with `groupName` from `@inkling/vault`; using the label doubles a segment
(`a/b/c/d` renamed to `d` becomes `a/b/c/c/d`).
