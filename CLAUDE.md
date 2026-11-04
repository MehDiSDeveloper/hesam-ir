# CLAUDE.md

Guidance for Claude Code (claude.ai/code) working in this repository.

## What this is

The personal site of **Hassan Naderirad** (حسن نادری‌راد) — a civil engineer
(MSc, construction management) working in project planning and control, delay
analysis and scheduling in Primavera P6 / MS Project. A portfolio, a blog and a digital
business card in one Django app, in **three languages** (Persian, English,
German). It is also the link and the QR code he hands people, so the two things
it must never be are slow and ugly.

The stance of the whole project: **a strong front end over a deliberately
small back end.** Nine views, one SQLite file, no API, no build step, no
JavaScript framework. Every design decision below exists to keep it that way
while still allowing the site to grow.

## Commands

**The site runs in Docker only** — not with a bare `runserver` on the host.
Every command goes through the container:

```bash
docker compose up --build -d                                     # port 8007
docker compose exec web python manage.py migrate                 # after any model change
docker compose exec web python manage.py makemigrations content
docker compose exec web python manage.py seed_profile            # the REAL content, idempotent
docker compose exec web python manage.py seed_profile --wipe     # replace projects/skills/roles
docker compose exec web python manage.py seed_articles          # the first two articles, fa/en/de — creates missing ones only
docker compose exec web python manage.py seed_demo               # placeholder content — overwrites the real profile
docker compose exec web python manage.py createsuperuser         # to reach /admin/
docker compose exec web python manage.py check
```

Tests live in `tests/` and run with `docker compose exec web python manage.py test tests`.
They are stock Django test classes so `pytest-django` can pick them up
unchanged later. `test_geo_language.py` pins the redirect; `test_pages.py` pins
every route in all three languages, the services offer, per-language post SEO,
the sitemap and the Markdown rendering.

### Promo copy (for recording Instagram videos)

A second, throw-away copy of the site for recording promo videos, with the
**real content**: `promo/up.sh` unpacks the newest nightly backup from
`G:\apps backup\<date>\hesam-ir.tar.gz` into `data/promo/`, deletes the contact
messages from the copy (visitors' private data), and serves it on
`http://127.0.0.1:8017` as compose project `hesam-promo` (DEBUG on, no Bale, no
geo redirect). Production and the dev database in `data/` are never touched; no
mock data is needed because the real profile, projects and articles are there.

```bash
bash promo/up.sh            # start (restores the backup only if data/promo is empty)
bash promo/up.sh --fresh    # restore the newest backup again
bash promo/down.sh          # remove it all: container, image, data/promo/
```

The data lives under `data/promo/`, not `promo/data/`, because `deploy.sh`
skips only the root `data/` and would otherwise upload a database copy to the
server. The capture script and the recordings live outside this repo, in
`G:\Repos\promo\hesam-ir\` (see `G:\Repos\promo\SPEC.md`).

## The shape of the project

```
config/        settings, urls, wsgi          — the whole Django configuration
apps/core/     views, forms, i18n strings, template tags, jalali
apps/content/  models, admin, seed command   — everything a visitor reads
templates/     base.html + one file per page
static/        site.css, app.js, self-hosted fonts
data/          db.sqlite3, media/, staticfiles/  — THE one volume in production
```

`data/` is the only directory that survives a redeploy, and everything
persistent is inside it on purpose: the database, uploads and collected static
are one mount, so hosting is one container and one disk.

## Detailed docs (read only the one your task touches)

Details live in `docs/agents/`. Before changing an area, read its file; after changing it, update that file in the same commit.

- `docs/agents/architecture.md`: content in the database, translation columns, URLs and the language prefix, Jalali/Gregorian dates, JavaScript as enhancement, the admin, where the site grows. Read before changing models, content, routes or JS.
- `docs/agents/design.md`: the design system (tokens, typography, components, layout). Read before any template or CSS change.
- `docs/agents/contact.md`: the contact form and the digital business card.

## Production: where and how this site is live

> A deploy changes the **live** site. Ask the user before deploying.

| | |
|---|---|
| URL | https://hasan-naderi.ir (`www.` and `http://` redirect here) |
| Not this app | `static.hasan-naderi.ir` is the owner's personal Xray/Tor proxy (Caddy block, see RUNBOOK "Tor proxy"), not part of the site. Don't use the name `static.` for the site |
| Server | VPS `91.207.18.218` (Webdade, Ubuntu 24.04). From Windows: `ssh vps` → user `deploy` (key login, passwordless sudo, in the `docker` group) |
| App dir | `/srv/hesam-ir/`: code (replaced on every deploy), `.env` (production secrets, only on the server), `data/` (the volume; deploy never touches it) |
| Container | published on `127.0.0.1:8007` → 8000. Only Caddy is public (ports 80/443) |
| Reverse proxy | Caddy on the host, automatic Let's Encrypt HTTPS. Config source `G:\Repos\devops\server\caddy\Caddyfile`, applied with `bash /g/Repos/devops/caddy-apply.sh` |
| Runbook | `G:\Repos\devops\RUNBOOK.md` (server layout, logs, restart, backups, DNS). Keep it updated after any server change |
| Source code | GitHub `MehDiSDeveloper/hesam-ir` (public). Only a backup/history: deploy uploads the local working copy, not git |

**Deploy** (Windows PowerShell; takes the **local working copy**, uncommitted changes included, git is not involved):

```
G:\Repos\devops\deploy.ps1 hesam-ir
```

It uploads the repo without `.git`, `.venv`, `node_modules`, `.next`, `.env*`, `data/` and the dev-only compose file,
strips CRLF from `*.sh`, rsyncs into `/srv/hesam-ir/` (keeping `.env` and `data/`), runs `docker compose up -d --build`
and waits for a 200 on `http://127.0.0.1:8007/healthz`. Migrations run in the container's start script, so there is no manual step.

**Compose on the server.** The server `.env` sets `COMPOSE_FILE=docker-compose.yml:docker-compose.prod.yml`, so a plain `docker compose …` in `/srv/hesam-ir` uses the prod override. `docker-compose.prod.yml` is not in this repo; it lives in `G:\Repos\devops\server\hesam-ir\` and is shipped by `deploy.sh`. It replaces the port with `127.0.0.1:8007`. `docker-compose.override.yml` is dev-only and is never uploaded.
If you change the service name, the container port or the published port here, update `G:\Repos\devops\`
(`deploy.sh`, `server/hesam-ir/`, the Caddyfile) in the same change, or the live site breaks.

**Production environment** lives only in `/srv/hesam-ir/.env` (mode 600). A new variable the code needs must be added there too,
not only to `.env.example`. Change a key without opening the file (it backs up `.env` and re-creates the container):
`printf 'KEY=value\n' | bash /g/Repos/devops/env-set.sh hesam-ir`. Never print, copy into chat or commit its values.

**Look at the live app:**

```
ssh vps "cd /srv/hesam-ir && docker compose ps && docker compose logs --tail 100"
```

**Backups:** `data/` is backed up every night (03:30) to `/var/backups/apps/` on the server and pulled daily to `G:\apps backup` on Windows; 14 days are kept in each place. How to restore: RUNBOOK → Backups.

**Specific to this app:**

- Uploads (`/media/`) are served by **Caddy** from `/srv/hesam-ir/data/media`, because Django serves them only with `DEBUG` on.
- The admin login comes from `DJANGO_ADMIN_USERNAME` / `DJANGO_ADMIN_PASSWORD` in the server `.env`. `ensure_admin` re-applies
  them on **every boot**, so change the password in `.env`, not in the admin. Without `DJANGO_ADMIN_PASSWORD` the container
  does not start (there is no default; the old default `raad505` is public in git history and must never be used again).
- The Bale bot token in the server `.env` is the **production** bot. `start.sh` registers the webhook
  `https://hasan-naderi.ir/bale/<secret>/` on every boot. Don't run the same token locally: use a separate test bot in the local `.env`.
- `start.sh` is saved with CRLF on Windows. `deploy.sh` fixes that on upload; the image itself would not start with CRLF.
- The live database started empty on 2026-09-30 with `seed_profile` + `seed_articles`. **Never run `seed_demo` on the server**:
  it overwrites the real profile.
- One-off commands: `ssh vps "cd /srv/hesam-ir && docker compose exec -T web python manage.py <cmd>"`.

## Deployment

One container, one process, one volume:

```
docker compose up --build     # or: docker build -t naderirad . && docker run …
```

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
`DEBUG`. Uploads under `data/media/` are served by Django in `DEBUG` and by the
front proxy or WhiteNoise in production — **if uploads 404 on the host, that is
the thing to check first.**

Environment variables are documented in `.env.example`. Only two matter:
`DJANGO_SECRET_KEY` (rotating it logs out every admin session) and
`DJANGO_ALLOWED_HOSTS`. Set `DJANGO_SITE_URL` to the real domain — the canonical
tag, the `hreflang` alternates, the sitemap and **the QR code** all read it, so
a wrong value ships a QR pointing at the wrong host.

## Things that will bite

- **Persian text on an `/en/` or `/de/` page is an empty `_en`/`_de`
  column, not a code bug** — `tr()` falls back to Persian. From 2026-09-30
  the live profile's name, headline, intro, bio, now and availability had no
  English or German, and on 2026-10-15 they were filled from `seed_profile`
  (only the empty columns). The likely cause was a scripted POST to the
  profile's admin form: Django saves every field the POST leaves out, unless
  it has a default, as empty. Edit in the admin from a browser (it sends
  every field) or in `manage.py shell`; never POST part of an admin form.
- **`{# … #}` in a Django template is single-line only.** A multi-line one
  leaks into the rendered page as visible text. Use `{% comment %}` for
  anything over one line — every long comment in `templates/` already does.
- **Every views module that renders a translated field must load `site_tags`.**
  `{% load site_tags %}` at the top; forgetting it is a render-time error, not
  a silent miss.
- **`Profile.save()` forces `pk = 1`.** There is one person on a personal site.
  Do not try to create a second row.
- **`data/` is in `.gitignore` and `.dockerignore`.** The database is never
  committed and never baked into the image.
- **Every key in `Profile.links` needs two things**: an icon `#i-<key>` in
  `templates/partials/icons.html` and a label `channel.<key>` in
  `apps/core/i18n.py`. The key for mail is `email`, not `mail` — both icon ids
  exist for that reason. A missing icon is an empty button; a missing label
  renders as the key.
- **The QR plate is light in both themes** (`--qr-plate`, `--qr-ink`, defined
  once in `:root`). Do not "fix" it to follow dark mode: many phone cameras
  cannot read a light-on-dark code.
- **Fixed background layers are sized in `lvh`/`svh`, never `dvh` or
  `innerHeight`.** On a phone the address bar slides away at the start of a
  scroll and the dynamic viewport grows. Anything sized to it resizes and
  jumps, and a canvas whose size changes is also cleared. The canvases measure
  their own box and skip a resize that changes nothing. The network also keeps
  running through a touch scroll, because pausing it froze the background
  under the finger.
- **In the preview pane, a hidden or covered window pauses animation frames,
  CSS animations and `IntersectionObserver`.** Screenshots of a scrolled page
  then come back blank and the header never reports `is-stuck`. That is the
  pane, not the page — check with computed styles, or inject a style that
  zeroes animation and add `.is-in` to every `.reveal` before capturing.
