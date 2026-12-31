# Hosted Reviewlution waitlist — status Dec 31, 2026 (overnight)

## Done
- Site built: index.html + logo.webp in this folder. Positioning: one-click import, language filter, picture-only, edit text/rating, auto-translate, widgets, photo reviews. No pricing. Reviewlutionary wording.
- Deployed free on GitHub Pages (existing Propele account, public repo Propele/reviewlution-site): https://propele.github.io/reviewlution-site/ — verified HTTP 200, logo 200, content present.
- Signup form (hero + closing): POSTs via FormSubmit AJAX to support@reviewlution.app inbox (storage = signup emails in support inbox), with _autoresponse ack calling signer Reviewlutionary. Honeypot included. No SMTP password used or needed.
- Local test passed (200, content, logo).
- Current reviewlution.app redirect and email DNS untouched.

## Blockers needing Ammar
1. FormSubmit activation: first form submission sends a one-time activation email to support@reviewlution.app; Ammar must click Activate in that inbox. Until then signups/ack do not deliver. My test POST Dec 31 timed out on approval card (he was asleep) — not sent, do not assume activation email exists. After he approves, submit one test signup, he clicks activation, submit again, verify signup email in support inbox + ack received.
2. DNS cutover approval (after 1 verified): Namecheap — remove URL redirect records, apex A -> 185.199.108.153/.109.153/.110.153/.111.153, www CNAME -> propele.github.io, preserve MX/SPF/DKIM exactly, add CNAME file (reviewlution.app) + custom domain in GitHub Pages settings, enforce HTTPS (cert may take up to ~1h). Note: GitHub Pages apex has no redirect www->apex handling beyond DNS; both serve same site.
3. Ack sender: FormSubmit autoresponse comes from FormSubmit, not support@ itself (reply-to support). True support@-sent ack needs SMTP password via secure entry (and he should rotate the password exposed in screenshot Dec 31) or Kashan backend. Also no spot number in hosted ack (static site can't count); Space version had spot numbers.
4. Signup storage is support inbox emails only — no dashboard/CSV/duplicate detection like the Space. Export = search inbox. Acceptable interim; proper backend later.

## Alternatives checked
- Oracle AlwaysFree-ARM: no SSH key/credentials available to Marcus.
- Cloudflare/Netlify/Vercel: no connected accounts; new account signup needs Ammar.
- GitHub Pages chosen: account already authenticated, free, HTTPS, custom domain supported.
