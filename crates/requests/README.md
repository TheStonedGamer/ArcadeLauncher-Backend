# ArcadeLauncher-Requests

A small **Rust / axum 0.7 / tokio** web service that lets logged-in ArcadeLauncher
users **request game releases** they'd like added to the catalog, search IGDB to
pick the exact release, and upvote each other's requests. Admins triage the board
(approve / fulfill / decline). It runs as a **separate binary** alongside the main
[ArcadeLauncher-Server](https://github.com/TheStonedGamer/ArcadeLauncher-Server),
sharing the same MariaDB and the same launcher accounts.

## How it fits in

- **Shares the database** with `arcadelauncher-server` — authenticates against the
  same `admin_users` table (same usernames/passwords/TOTP) and reads IGDB
  credentials from the same `server_settings` table. No duplicated secrets.
- **Owns four tables only**, created on startup by `ensure_schema`:
  `game_requests`, `request_votes`, `request_ratings`, `request_sessions`. It
  never modifies the main server's tables.
- **Own port** (`8723`) and its own browser session cookie (`arq_session`,
  30-day TTL, SHA-256-hashed token stored server-side).
- **Two ways to authenticate.** The web UI uses the `arq_session` cookie from a
  form login. API clients may instead send `Authorization: Bearer <token>` using
  the **launcher's** per-user token — it's validated against the catalog server's
  shared `launcher_tokens` table, so the in-client board reuses the token the
  launcher already holds (no separate login). The cookie is tried first; the
  Bearer header is the fallback.

## Endpoints

| Method | Path                          | Auth      | Purpose                              |
|--------|-------------------------------|-----------|--------------------------------------|
| GET    | `/`                           | —         | Single-page web UI                   |
| GET    | `/health`                     | —         | Liveness / version                   |
| POST   | `/login`                      | —         | Form login (username, password, totp)|
| POST   | `/logout`                     | session   | Clear session                        |
| GET    | `/api/me`                     | cookie/bearer | Current session info             |
| GET    | `/api/search?q=&platform=`    | session   | IGDB search; optional `platform` filter (abbreviation/name, blank = any) |
| GET    | `/api/requests`               | session   | List the board (incl. `ratingAvg`/`ratingCount`/`myRating`) |
| POST   | `/api/requests`               | session   | Create a request (dupe → upvote)     |
| POST   | `/api/requests/:id/vote`      | session   | Upvote                               |
| POST   | `/api/requests/:id/rating`    | session   | Rate the game 1–5 stars (`{stars}`); one per user, changeable; returns fresh avg |
| POST   | `/api/requests/:id/status`    | **admin** | Set pending/approved/fulfilled/declined |

## Configuration (environment)

| Var                        | Default     | Notes                                   |
|----------------------------|-------------|-----------------------------------------|
| `ARCADE_REQ_HOST`          | `127.0.0.1` | Bind address                            |
| `ARCADE_REQ_PORT`          | `8723`      | Bind port                               |
| `ARCADE_REQ_SECURE_COOKIE` | `false`     | Set `true` behind HTTPS                 |
| `ARCADE_DB_HOST`           | —           | Shared with the main server             |
| `ARCADE_DB_PORT`           | `3306`      |                                         |
| `ARCADE_DB_NAME`           | —           |                                         |
| `ARCADE_DB_USER`           | —           |                                         |
| `ARCADE_DB_PASSWORD`       | —           |                                         |
| `ARCADE_REQ_SMTP_HOST`     | *(empty)*   | SMTP server. **Blank disables email.**  |
| `ARCADE_REQ_SMTP_PORT`     | `587`       | SMTP port                               |
| `ARCADE_REQ_SMTP_USER`     | *(empty)*   | SMTP username (Gmail: full address)     |
| `ARCADE_REQ_SMTP_PASSWORD` | *(empty)*   | SMTP password / app-password            |
| `ARCADE_REQ_SMTP_STARTTLS` | `true`      | `true` = STARTTLS (587); `false` = implicit TLS (465) |
| `ARCADE_REQ_NOTIFY_FROM`   | SMTP user   | From address (defaults to the SMTP user)|
| `ARCADE_REQ_NOTIFY_TO`     | `shinyjeesus@gmail.com` | Where new-request emails go |
| `ARCADE_REQ_PUBLIC_URL`    | *(empty)*   | Link included in the email body         |

### Email on new request

When a brand-new request is created (not an upvote of an existing one), the
service sends an email with the game's title, platform, year, requester, note,
cover art, and summary. It is **fire-and-forget**: failures are logged and never
block or fail the user's request. Email is only attempted when both
`ARCADE_REQ_SMTP_HOST` and `ARCADE_REQ_NOTIFY_TO` are set.

Gmail example (use an [app password](https://myaccount.google.com/apppasswords)):

```sh
ARCADE_REQ_SMTP_HOST=smtp.gmail.com \
ARCADE_REQ_SMTP_USER=shinyjeesus@gmail.com \
ARCADE_REQ_SMTP_PASSWORD=xxxxxxxxxxxxxxxx \
ARCADE_REQ_NOTIFY_TO=shinyjeesus@gmail.com
```

## Build & run

```sh
cargo build --release
ARCADE_DB_HOST=... ARCADE_DB_NAME=... ARCADE_DB_USER=... ARCADE_DB_PASSWORD=... \
  ./target/release/arcadelauncher-requests
```

The web UI (`src/index.html`) is embedded into the binary via `include_str!`, so
the single executable is fully self-contained.

## Deployment

Intended to run in the same Proxmox CT (`10.0.0.210`) as a systemd unit, behind
the nginx reverse proxy (`10.0.0.203`) at `location /requests` → `127.0.0.1:8723`.
Production deploys require explicit authorization.
