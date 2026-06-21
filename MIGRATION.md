# Backend monorepo — migration notes

This repo merges the two backend services that share one MariaDB into a single
Cargo workspace, with full git history preserved from both source repos.

```
ArcadeLauncher-Backend/
├── Cargo.toml              # [workspace] resolver=2, members, hoisted release profile
├── Cargo.lock              # single workspace lockfile
├── crates/
│   ├── server/             # arcadelauncher-server  (:8721 + admin :8722)
│   │   ├── VERSION         # source of truth for server version (client lockstep)
│   │   ├── deploy/         # server deploy artifacts
│   │   └── src/            # main.rs include!s the rest (crate-root scope)
│   └── requests/           # arcadelauncher-requests (:8723)
│       └── src/main.rs     # single-file binary + index.html
└── MIGRATION.md
```

## What was done (local, history-preserving)

1. `git subtree add` of `ArcadeLauncher-Server@main` → `crates/server` and
   `ArcadeLauncher-Requests@main` → `crates/requests`. Both repos' commit
   histories are intact (`git log -- crates/server` / `crates/requests`).
2. Root `Cargo.toml` workspace (`resolver = "2"`, two members).
3. The identical `[profile.release]` (strip / lto=thin / codegen-units=1) was
   **hoisted to the workspace root** — Cargo ignores profiles declared in member
   crates with a warning.
4. Per-crate `Cargo.lock` files removed; the workspace uses one root lockfile.
5. `cargo check --workspace` → both crates compile clean (only pre-existing
   warnings).

## What still needs rework before this replaces the two live repos

These are **not** done yet — they depend on the public/private visibility
decision and touch production, so they need explicit sign-off.

### 1. Visibility (the load-bearing decision)

The two source repos have **different** visibility, and a monorepo has only one:

| Repo | Today | Why it matters |
|---|---|---|
| `ArcadeLauncher-Server` | **public** | Prod deploys by `git pull` from it (CT has no creds); the AUR `arcadelauncher-git` package builds `main`; self-hosted runners clone it. |
| `ArcadeLauncher-Requests` | **private** | Deployed by **scp** *because* the CT can't pull it. |

- **Monorepo public** → Requests source becomes public. Tooling keeps working
  with the least change. Only acceptable if nothing in `crates/requests` is
  sensitive.
- **Monorepo private** → the server's public-pull deploy and the AUR-from-`main`
  build both break; add a deploy key to CT `10.0.0.210` and rework the AUR
  source, OR keep `ArcadeLauncher-Server` as a read-only public mirror.

### 2. Deploy

Today: server = git-pull on CT `10.0.0.210`; requests = scp to the same CT
(`:8723`). After the merge, one checkout builds **both** binaries:

```
cargo build --release -p arcadelauncher-server
cargo build --release -p arcadelauncher-requests
```

Install each binary into its own location and restart both systemd units. Pick
git-pull *or* scp for both based on the visibility choice above. Keep the
server's ~25s startup-bind delay in mind when polling `/api/health`.

### 3. CI / auto-bump bot

The server's CI auto-bumps `VERSION` and tags `server-vX.Y.Z` on every push to
`main`. In the monorepo:

- **Path-filter** the workflows so a `crates/requests/**`-only change does not
  rebuild/redeploy the server (and vice-versa).
- Keep `crates/server/VERSION` as the server's source of truth — it stays in the
  client↔server **major.minor lockstep**. Requests is **not** in that lockstep;
  version it via its `Cargo.toml` (or a separate `crates/requests/VERSION`).
- Namespace tags per crate: `server-vX.Y.Z` (already the server's scheme) and
  `requests-vX.Y.Z` for independent release trains.

### 4. Optional follow-up: a `shared` crate

Both binaries open the same MariaDB and re-declare overlapping concerns
(db pool, row models, crypto/auth helpers). A `crates/shared` library extracted
from `crates/server/src/{db,models,crypto}.rs` and consumed by both would remove
that duplication — but it's a real refactor with compile risk, so it's
intentionally deferred until the workspace itself is settled and deploying.

## Verifying history is intact

```bash
git log --oneline -- crates/server    | tail -3   # server's earliest commits
git log --oneline -- crates/requests  | tail -3   # requests' earliest commits
git rev-list --count HEAD                          # 202+ commits total
```
