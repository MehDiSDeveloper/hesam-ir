# Backlog

Requested work not done yet: bugs, changes, features. Rules: `CLAUDE.md` → "Backlog".
One line per item: `- [ ] YYYY-MM-DD · bug|change|feature · short description`

## Open

- [ ] 2026-12-28 · bug · `.env.example` does not list `DJANGO_SITE_URL`; without it the QR code, canonical links and sitemap use `https://hesam.ir`.
- [ ] 2026-12-28 · bug · `.claude/launch.json`: `hesam-dev` opens port 8005 (hooshmand-ir; ours is 8007), and `hesam-runserver` uses the venv though the site is Docker only.
