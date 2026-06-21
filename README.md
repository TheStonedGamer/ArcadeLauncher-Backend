# ArcadeLauncher Backend (monorepo)

Cargo workspace containing the two backend services that share one MariaDB:

- `crates/server`   — `arcadelauncher-server` (REST `/api/*` + `/ws/social`, :8721, admin :8722)
- `crates/requests` — `arcadelauncher-requests` (Game Requests, :8723)

Both were merged here from their standalone repos with full history preserved
via `git subtree`. See `MIGRATION.md` for layout, build, and deploy notes.
