# Weekly Health Report — 2026-12-21

> Generated automatically. Repos: `adelelo13/agentlenz`, `adelelo13/dockwright-macos-agent`.

## Summary

| Repo | Health |
|---|---|
| agentlenz | ⚠️ warning |
| dockwright-macos-agent | ⚠️ warning |

---

## agentlenz — ⚠️ warning

**Stale branches**
- Local: none (only `main`).
- Remote: 13 branches; 11 are `standup-*` branches and 1 is `claude/temp-meters-dab-pots-lcvi3w`. Most are likely merged or abandoned and can be pruned (remote merge status not verified because the clone holds only `main`).

**Dependencies**
- `backend/pyproject.toml` and `sdk/pyproject.toml` use open lower bounds (`>=`); `uv.lock` pins versions. No outdated-check tool was run for Python.
- `dashboard/package.json` (`npm outdated`): next 16.2.1 → 16.5.3, react / react-dom 19.2.4 → 19.3.1, @tanstack/react-query and recharts have minor bumps.

**Code quality**: 0 TODO/FIXME/HACK in .py/.ts/.js/.swift.

**Tests** (run via `uv run --extra dev pytest`)
- backend: 17 passed
- sdk: 25 passed, 1 skipped. An atexit `EventClient.flush` raises `RuntimeError: Call agentlenz.init()` at interpreter exit (noisy, not a failure).
- dashboard: no test script.
- Note: backend pytest-asyncio warns that `asyncio_default_fixture_loop_scope` is unset.

**Git hygiene**
- Working tree clean, 0 stashes.
- 50 `__pycache__/*.pyc` files are tracked in git; add them to `.gitignore` and `git rm --cached` them.
- ~130 `standup-*.md` files cluttering the repo root; consider moving them to `docs/standups/`.
- Largest tracked files are lockfiles (408 KB max). No large binaries.

---

## dockwright-macos-agent — ⚠️ warning

**Stale branches**: local only `main`. Remote has `fix/bug-audit-v1`, which is not merged into `main`; review it and merge or delete.

**Dependencies**: no Package.swift, package.json, requirements.txt or pyproject.toml (Xcode project with no SPM packages, as intended).

**Code quality**: 0 TODO/FIXME/HACK.

**Tests**: no test suite exists (no test target or test files) and `swift test` / `xcodebuild` cannot run on this Linux host. Not verified by this run.

**Git hygiene**: working tree clean, 0 stashes. Largest tracked files are `assets/demo.mov` (1.5 MB) and ONNX models (about 1.2 MB each). Nothing alarming.

---

## Recommended actions
1. Untrack committed `__pycache__` files in agentlenz.
2. Prune stale remote `standup-*` and `claude/temp-*` branches.
3. Review or merge `fix/bug-audit-v1` in dockwright-macos-agent.
4. Add a test target to dockwright-macos-agent.
5. Consider upgrading Next.js and React in the dashboard.
