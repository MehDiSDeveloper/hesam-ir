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
small back end.** A dozen page views, one SQLite file, no API, no build step, no
JavaScript framework. Every design decision below exists to keep it that way
while still allowing the site to grow.

The same core also runs `hooshmand-ir` and `montazeri-ir`: a fix to the shared code
usually belongs in all three repos.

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
every route in all three languages, the services offer, articles, per-language
post SEO, the sitemap, `ensure_admin` and the Markdown rendering; `test_contact.py`
and `test_bale.py` pin the form and its bot; `test_admin_upload.py` the uploads.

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

## Docs: read only the one your task touches

After changing an area, update its file in the same commit.

- `docs/agents/architecture.md`: read before changing models, content, seeds, routes, languages, SEO, dates, JavaScript or the admin.
- `docs/agents/design.md`: read before any template or CSS change (colour tokens, typography, components, motion, RTL, theme).
- `docs/agents/contact.md`: read when you touch the contact form, the Bale bot and its status buttons, or the digital business card.
- `docs/agents/production.md`: read before any deploy, server, env, backup or admin-login task, or when the live site misbehaves.
- `docs/agents/promo.md`: read when you record a promo video or need a throw-away copy with the real content.

## Live site

https://hasan-naderi.ir, on the shared VPS. Read `docs/agents/production.md` before a deploy;
the only way is `G:\Repos\devops\safe-deploy.ps1 hesam-ir`.
This is a client's production: get the owner's OK before a deploy.
**Never run `seed_demo` on the server**: it overwrites the real profile.

## Things that will bite

- **Persian text on an `/en/` or `/de/` page is an empty `_en`/`_de`
  column, not a code bug**: `tr()` falls back to Persian.
- **Never POST part of an admin form from a script.** Django saves every field the
  POST leaves out, unless it has a default, as empty. That is the likely way `hesam-ir`
  and `montazeri-ir` lost their live English and German profile texts. Edit in the admin
  from a browser (it sends every field) or in `manage.py shell`; the texts are in `seed_profile`.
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
- **In the preview pane, a hidden or covered window pauses animation frames,
  CSS animations and `IntersectionObserver`.** Screenshots of a scrolled page
  then come back blank and the header never reports `is-stuck`. That is the
  pane, not the page — check with computed styles, or inject a style that
  zeroes animation and add `.is-in` to every `.reveal` before capturing.
