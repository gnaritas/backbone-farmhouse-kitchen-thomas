# DEPLOY.md — Backbone Farmhouse Kitchen (Thomas, WV)

**Slug:** `backbone-farmhouse-kitchen-thomas` · **Card:** t_6f818076 · **Built:** 2026-12-07
**Live (demo, noindex):** https://backbone-farmhouse-kitchen-thomas-demo.up.railway.app
**Railway:** ws "Ramon Leon's Projects" · project `onsmalltalk-fleet-4` (feec1b5b-1971-4b1d-8103-4629b9fc300b) · service `backbone-farmhouse-kitchen-thomas` (497d343d-a44d-4d67-8645-db38e5482354) · domain id f5b93dc6-e6c6-4545-8ec6-c2eaa78ea71a
**GitHub:** https://github.com/gnaritas/backbone-farmhouse-kitchen-thomas (public)
**Final deploy:** e29c406f-9aab-475e-8b43-bbbd0fae6cbf (SUCCESS) — supersedes af6954ad (first) + 857761a8 (Brevo var redeploy)

## Stack
- static template v2, 9 pages; node server.js (railpack provider pin, NOT staticfile — build log confirms "Using provider Node from config")
- contact form: POST /contact -> Brevo HTTP API v3 (htmlContent/textContent keys) -> jarvis+websites@; BREVO_API_KEY set via `railway variable set --stdin` (xkeysib extraction from secrets/brevo_smtp_key.txt line 2)
- funnel: canonical OPEN/CLICK/CONTACT JSON lines (URLSearchParams token parse); footer /pixel.gif silent; byte-identical lane pixel
- noindex: per-page meta robots + server x-robots-tag header (NOINDEX const)

## Proof receipts (2026-12-07)
- _verify.py: PASS 9 pages, 0 fail 0 warn
- page walk: / /about /farm /menu /visit /contact /privacy /thanks all 200; /nope 404; /healthz 200 "ok"
- /open?t=backbone-farmhouse-kitchen-thomas-t1 -> 200 image/gif 43B
- POST /contact -> 303 /thanks; MAILSENT <202612071627.60850314250@smtp-relay.mailin.fr> (final container)
- render sweep: 24 shots (1280 + 390), DOM gates 0 fails, per-shot vision clean after 2 polish fixes (farm grid 3-col, footer pin)

## Photos — LIVE (2026-12-12, watch card t_0b48e36b)
- GBP harvester re-run post-open: still NOMATCH (no Google listing). Owner FB page found live: facebook.com/profile.php?id=61596901539147 (875 followers, "officially open", no-reservations, women-owned, links backbonefarmhousekitchen.com)
- 7 own photos harvested via browser; vision-checked all 7; injected 4 (ruling max): hand-painted entrance sign (reads BACKBONE FARMHOUSE KITCHEN), dining room, menu-on-table (reads name), Backbone Farm produce display. Held: owner portrait, logo graphic (art not photo), video thumb
- Receipt: photos/photos_receipt.json (source=facebook-page). Deploy 1363ee3d SUCCESS: gph-sec live, 4/4 assets 200, robots OK, /open pixel + log line OK, _verify OK. Gallery renders 3-col desktop / 2-col mobile, no overflow
- Gallery watch card t_0b48e36b COMPLETE; pitch seat t_95be9f90 (12-14) gate now SATISFIED (>=3 own photos live)

## Pitch — PARKED, NOT SENT
- Card ruling: owner-local pitch window AFTER opening day. Grand opening Fri 2026-12-11. tz America/New_York (seeded lane.db shop_tz).
- t1 send seat: wake 2026-12-14T07:30:00-05:00 (Mon, in-window ET). v7 subject "Website demo for Backbone Farmhouse Kitchen". Founder bundle $249 + $39/mo care, 31-day trial (lane.db links = canonical).
- Ladder: t2/t3/t4 at +5/+10/+15 business days; every touch 07:00-17:00 recipient-local via tz_gate.py.

## Gotchas carried
- domain rename: `railway domain update --domain <host> <domain-id>` (positional id required)
- service creation on a fleet project: GraphQL serviceCreate (CLI has no service create); then `railway link -p <proj> -s <svc> -e production` before `railway up`
- redeploy wipes container log history — funnel proofs must be re-fired on the FINAL container (done: e29c406f)
- about.html uses p.qattrib for blockquote attributions (blockquote <footer> collided with _verify footer-identical gate)
