# Production: where and how hasan-naderi.ir is live

What: server, deploy, boot, production env, logs, backups, and what is special on the live site.
Read when: you deploy, change env or the server, restore data, or the live site misbehaves.
Not here: server-wide facts (`G:\Repos\devops\RUNBOOK.md`; update it after any server change); running locally (`CLAUDE.md`).

## Where

| | |
|---|---|
| URL | https://hasan-naderi.ir (`www.` and `http://` redirect here) |
| Not this app | `static.hasan-naderi.ir` is the owner's personal Xray/Tor proxy (Caddy block, see RUNBOOK "Tor proxy"), not part of the site. Don't use the name `static.` for the site |
| Server | VPS `91.207.18.218` (Webdade, Ubuntu 24.04). From Windows: `ssh vps` → user `deploy` (key login, passwordless sudo, in the `docker` group) |
| App dir | `/srv/hesam-ir/`: code (replaced on every deploy), `.env` (production secrets, only on the server), `data/` (the volume; deploy never touches it) |
| Container | published on `127.0.0.1:8007` → 8000. Only Caddy is public (ports 80/443) |
| Reverse proxy | Caddy on the host, automatic Let's Encrypt HTTPS. Source: `G:\Repos\devops\server\caddy\Caddyfile`, applied with `bash /g/Repos/devops/caddy-apply.sh` |
| Runbook | `G:\Repos\devops\RUNBOOK.md` (server layout, logs, restart, backups, DNS). Keep it updated after any server change |
| Source code | GitHub `MehDiSDeveloper/hesam-ir` (public). Only a backup/history: deploy uploads the local working copy, not git |

## Deploy

From PowerShell, with everything committed:

```
G:\Repos\devops\safe-deploy.ps1 hesam-ir
```

- This is a client's production: get the owner's OK first (root `CLAUDE.md`).
- It takes a snapshot, uploads the local working copy, rebuilds, checks health and rolls back by itself; steps and exit codes:
  `G:\Repos\devops\RUNBOOK.md` → "Deploy an update". Never call `deploy.sh` or `deploy.ps1` directly.
- Never uploaded: `.git`, `.venv`, `node_modules`, `.next`, `.env*`, the root `data/` and the dev-only compose file. CRLF is stripped from `*.sh`.
- Health check: 200 on `http://127.0.0.1:8007/healthz`. Migrations run in the container's start script, so there is no manual step.

## Compose on the server

- The server `.env` sets `COMPOSE_FILE=docker-compose.yml:docker-compose.prod.yml`, so a plain `docker compose …` in `/srv/hesam-ir`
  uses the prod override.
- `docker-compose.prod.yml` is not in this repo: it lives in `G:\Repos\devops\server\hesam-ir\` and is shipped by the deploy.
  It replaces the port with `127.0.0.1:8007`.
- `docker-compose.override.yml` is dev-only and is never uploaded.
- A changed service name, container port or published port must be changed in `G:\Repos\devops\` too
  (`deploy.sh`, `server/hesam-ir/`, the Caddyfile) in the same change, or the live site breaks.

## Boot and environment variables

One container, one process, one volume. The same thing locally: `docker compose -f docker-compose.yml up --build`.

`start.sh` is the whole boot: `migrate`, then `ensure_admin`, then
`collectstatic`, then gunicorn. **`ensure_admin` guarantees the owner's login,
with the same credentials after every deploy**: the environment is the source of
truth. It creates the superuser `DJANGO_ADMIN_USERNAME` (default `hesam`) with
`DJANGO_ADMIN_PASSWORD` if it is missing, re-enables active/staff/superuser, and
sets the password back to the env value whenever it differs. There is **no
default password** (the repo is public): without one the command fails and so
does the boot. The dev override's command runs it too, so the local `.env`
needs `DJANGO_ADMIN_PASSWORD` as well.
WhiteNoise serves static with a one-year cache and a hashed manifest outside
`DEBUG`. Uploads under `data/media/` are served by Django in `DEBUG` and by
Caddy in production — **if uploads 404 on the host, that is the thing to check first.**

Environment variables are documented in `.env.example`. The ones that matter most:
`DJANGO_SECRET_KEY` (rotating it logs out every admin session) and
`DJANGO_ALLOWED_HOSTS`. Set `DJANGO_SITE_URL` to the real domain — the canonical
tag, the `hreflang` alternates, the sitemap and **the QR code** all read it, so
a wrong value ships a QR pointing at the wrong host.
Its default in `config/settings.py` is `https://hesam.ir`, which is not the live domain,
and `.env.example` does not list it.

## Change the production env

- It lives only in `/srv/hesam-ir/.env` (mode 600). A new variable the code needs must be added there too, not only to `.env.example`.
- Change a key without opening the file (it backs up `.env` and re-creates the container):
  `printf 'KEY=value\n' | bash /g/Repos/devops/env-set.sh hesam-ir`. Never print, copy into chat or commit its values.

## Logs and backups

```
ssh vps "cd /srv/hesam-ir && docker compose ps && docker compose logs --tail 100"
```

`data/` is backed up every night (03:30) to `/var/backups/apps/` on the server and pulled daily to `G:\apps backup` on Windows;
14 days are kept in each place. How to restore: RUNBOOK → Backups.

## Specific to this site

- Uploads (`/media/`) are served by **Caddy** from `/srv/hesam-ir/data/media`, because Django serves them only with `DEBUG` on.
- The admin login comes from `DJANGO_ADMIN_USERNAME` / `DJANGO_ADMIN_PASSWORD` in the server `.env`. `ensure_admin` re-applies
  them on **every boot**, so change the password in `.env`, not in the admin. Without `DJANGO_ADMIN_PASSWORD` the container
  does not start (there is no default; the old default `raad505` is public in git history and must never be used again).
- The Bale bot token in the server `.env` is the **production** bot. `start.sh` registers the webhook
  `https://hasan-naderi.ir/bale/<secret>/` on every boot. Don't run the same token locally: use a separate test bot in the local `.env`.
- `start.sh` is saved with CRLF on Windows. `deploy.sh` fixes that on upload; the image itself would not start with CRLF.
- The live content came from `seed_profile` + `seed_articles`. **Never run `seed_demo` on the server**:
  it overwrites the real profile.
- One-off commands: `ssh vps "cd /srv/hesam-ir && docker compose exec -T web python manage.py <cmd>"`.
