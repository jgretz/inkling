---
id: 9696bd39-b5bb-4515-bc19-82e5262ee5af
subject: "Testing in inkling: happy-dom traps, guards that guard, headless frontend, worker gates"
basis: ["pr#4", "pr#6", "pr#22", "pr#25", "commit:af8c82e", "commit:0f5f40e", "command:bun -e frontmatterSpan('---\\ntitle: *x*\\n---')", "doc:bunfig.toml", "doc:docs/testing.md"]
verified_at: 2026-12-01
anchors: ["scripts/dom-setup.ts", "bunfig.toml", "package.json", "apps/desk/tests/editor-typography.test.tsx", "apps/desk/src/lib/bridge.ts", "packages/vault/src/frontmatter.ts", "packages/vault/src/groups.ts"]
---

# Testing in inkling

`docs/testing.md` covers what the suite cannot see (WebKit, permissions,
layout). This page is the traps inside it.

## happy-dom is not a browser

- `getComputedStyle` drops any `var()` whose property is undefined; inject a
  `:root` style with sentinel font families before asserting faces.
- rem inside `calc()` resolves to px, ch does not (`calc(62ch + 48px)`); compare
  against computed values, not authored literals.
- em font sizes compound wrongly (a 1.5em child of 18px reads 40.5px); assert an
  em size only as the authored string on the declaring element.
- There is no cascade: same-specificity rule collisions are invisible.

## Guards must be able to fail

Several first-pass tests were green while guarding nothing:

- an assertion against a value the test itself constructed (a hardcoded class
  compared with itself, a counter effect keyed on an object that never changed
  the counter); read state back from the rendered DOM or the real trigger;
- a "container match keeps its children" tree-filter test where the child also
  matched on its own path; include a child that would only match via the
  parent's name leaking into its haystack.

## Fixtures

A frontmatter value `*x*` is a YAML alias, not emphasis: `yaml` throws, and
`parseDoc`/`frontmatterSpan` silently treat the file as having no frontmatter.
Use `_x_`.

## Seeing the real frontend

`bun run web` cannot open a vault: every `bridge.ts` call is a Tauri invoke.
Drive it with playwright-core against
`~/Library/Caches/ms-playwright/chromium_headless_shell-*`, with an
`addInitScript` defining `window.__TAURI_INTERNALS__ = {invoke,
transformCallback, metadata}`. The stub answers `load_settings`, `list_docs`,
`list_groups`, `read_doc`, `open_vault_db` (`{kind: 'ready'}`) and
`create_conversation` (a full Conversation; null crashes). Killing the spawned
`bun run web` orphans its vite child on port 1425; find that PID by worktree
path and kill it explicitly.

## Working in a toryo worker

- Planning notes and in-flight run tracking go in `WORKING.md` at the repo root
  (gitignored), not `docs/roadmap.md`: editing the roadmap leaves main dirty and
  conflicts with runs branched from `origin/main`. Touch the roadmap only when
  the operator asks.
- Run tests from the repo root (`bun run test <path>`): bun reads `bunfig.toml`
  from the cwd without walking up, so a workspace-dir run skips the happy-dom
  preload.
- GNU `timeout` is not installed.
- The gate-integrity hook rejects a gate whose exit status is lost (piping into
  `tail`, or quoted in a heredoc). Redirect to a log, `echo $?`, read a slice.
- A throwaway probe under `/tmp` cannot resolve workspace imports; run it from
  the worktree with `--preload ./scripts/dom-setup.ts` and absolute imports.
