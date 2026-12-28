# Contact: the form, the Bale bot, the business card

What: the form's rules and spam protection, the Bale notice with its status buttons, `/card/` and the vCard.
Read when: you touch the contact form, a bot message or button, or the business card.
Not here: contact channels on the profile (`docs/agents/architecture.md`); the live bot and its token (`docs/agents/production.md`).

## The contact form

`POST` → save → `redirect` with `?sent=1`, so a refresh can never resend.
Protection is a **honeypot** (`website`, invisible inside the form's own box
via `.hp` — never `left: -9999px`, which scrolls the Persian page sideways) plus a
per-session 60-second throttle from `settings.CONTACT_RATE_LIMIT_SECONDS`. No
captcha: for the volume a personal site attracts, a field a human never sees is
enough, and it costs the reader nothing.

**Email and phone are each optional, one is required.** They are one
`fieldset.reach` with one hint and one error, because the rule is about the
pair. `ContactForm.clean()` raises it (code `reach`, only when neither field
already has its own error), app.js repeats it before sending, and the
`message_has_reply_channel` CheckConstraint is the database's backstop. A phone
is stored normalised by `normalize_phone` (Persian digits → ASCII, separators
dropped, `00` → `+`, 7–15 digits). Pinned in `tests/test_contact.py`.

A spam submission is answered **with the same redirect a real one gets**. A bot
that can tell the difference will tune around the trap.

**Every saved message goes to the Bale bot** (`apps/core/bale.py`, stdlib
only): posted to each chat in `BALE_CHAT_IDS` with five buttons —
`Message.Status` new / read / rejected / archived / starred — and a press
changes the status and redraws the notification. Only chats in
`BALE_CHAT_IDS` may press or use `/new` and `/starred`; anyone else who writes
to the bot gets only their chat id (that is how the owner finds theirs). Sending
runs in a daemon thread so a slow Bale never delays the redirect. Updates come
to `/bale/<secret>/` (outside the language prefix; the secret is derived from
`SECRET_KEY` and the token unless `BALE_WEBHOOK_SECRET` sets one), registered on boot by `start.sh` → `bale_webhook`, which needs
an https `DJANGO_SITE_URL`; without one, `manage.py bale_poll` long-polls
instead. A press edits its own notice and a second press changes nothing;
keep it so (`G:\Repos\_rules\bot-buttons.md`). No token → nothing is sent. Pinned in `tests/test_bale.py`.

Nothing is emailed. Messages land in the database and are read at
`/admin/content/message/`. Adding email means one `send_mail` in
`apps.core.views.contact` and SMTP settings — deliberately not done, because an
SMTP credential in a container is a real cost and the admin list already works.

## The digital business card

`/card/` is one screen made to be handed over, and `/card/naderirad.vcf` is a
real vCard so a phone saves the contact rather than a screenshot. The QR is
rendered **server-side** by `segno` as inline SVG: it prints, it survives a
screenshot, and it needs no JavaScript to exist.

`segno` will not accept `currentColor`, so the code is drawn in a sentinel hex
and swapped in `apps/core/views.py`. That is what lets one SVG be legible in
both themes without rendering the QR twice.
