# Weekly Health Report — 2026-12-28

Repos covered: `adelelo13/agentlenz`, `adelelo13/dockwright-macos-agent`

---

## agentlenz — ✅ healthy

| Check | Result |
|---|---|
| Stale branches | None. Only `main` (local and `origin/main`). |
| Git hygiene | Clean tree, no stashes, no files over 1 MB. Latest commit `standup: 2026-12-28`. |
| TODO/FIXME/HACK | 0 in `.swift/.py/.ts/.js` files. |
| Tests: `sdk` | 25 passed, 1 skipped. |
| Tests: `backend` | 17 passed. |
| Tests: `dashboard` | No test script defined. |

**Dependencies**
- `backend/pyproject.toml` and `sdk/pyproject.toml` use loose `>=` pins. A fresh install resolved with no conflicts, and `pip list --outdated` flagged none of the declared packages.
- `dashboard/package.json` has these updates available (`node_modules` isn't installed here, so this comes from `npm outdated`):
  - `next` 16.2.1 → 16.5.3. The dependency is pinned exactly, with `eslint-config-next` pinned to match.
  - `react` and `react-dom` 19.2.4 → 19.3.1. Both are pinned exactly.
  - `@tanstack/react-query` and `recharts` are within their caret ranges, and the lockfile can move them to 5.109.0 and 3.11.3.
  - Recommendation: bump `next`, `react` and `react-dom` when convenient.

**Notes**
- The repo root holds about 140 `standup-*.md` files. Moving them into `docs/standups/` would reduce clutter.

---

## dockwright-macos-agent — ⚠️ warning

| Check | Result |
|---|---|
| Stale branches | None. Only `main` (local and `origin/main`). |
| Git hygiene | Clean tree, no stashes. Last commit 2026-04-06 (`chore: update UIAutomationTool`), so about 8 months with no activity. |
| Large files | `assets/demo.mov` (1.5 MB) and three ONNX models, each about 1.1–1.3 MB, are committed in `Dockwright/Resources/Models/`. The sizes are modest. |
| TODO/FIXME/HACK | 0 in the scanned file types, which matches the "no stubs" rule in CLAUDE.md. |
| Dependencies | No `Package.swift`, `package.json`, `requirements.txt` or `pyproject.toml`. It is an Xcode project with Apple frameworks only, so there is nothing to check. |
| Tests | Not run. This is a macOS/Xcode project and `swift` and `xcodebuild` aren't available on this Linux runner. |

**Notes**
- The warning is for inactivity and the untested status. Nothing is broken.
- CLAUDE.md still says the deployment target should be changed to 14.0. Check that the change was made.

---

## Summary

| Repo | Score |
|---|---|
| agentlenz | ✅ healthy |
| dockwright-macos-agent | ⚠️ warning |
