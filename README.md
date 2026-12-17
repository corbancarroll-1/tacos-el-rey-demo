# Tacos El Rey: demo website

Concept site for **Tacos El Rey**, 602 E University Ave, Georgetown, TX 78626, (737) 306-9061.
Live: https://corbancarroll-1.github.io/tacos-el-rey-demo/

## The pitch
Google shows "Add website": no menu, prices or hours of its own, so customers rely on Maps photos. This site gives them:
- Bilingual (English / Español toggle, remembered per visitor) menu with tabs for tacos, plates, breakfast and drinks.
- One true hours block with a live "Open now / closes at" pill.
- Call-ahead pickup in three steps, tap-to-call everywhere.

## What's real vs. guessed
| Item | Source |
|---|---|
| Name, address, phone, 4.7★ / 34 reviews, inside University Food Xpress, no website | Google Maps (Dec 2026) |
| Hours: Mon–Fri 6–3, Sat 6–2, Sun 7–2 | Google Maps. **Menu board says Sat until 3: confirm** |
| Full menu, plate prices, $3.50 breakfast tacos, specials (alambre, mini tacos, California burrito…) | The shop's own menu board + specials whiteboard (Google Maps photos) |
| Lunch taco prices | **Not posted**: site says "Ask" |
| Photos | Customer photos on Google Maps |

Look: Unbounded + Rethink Sans, royal blue / marigold / bone, crown motif.

## Stack & standards
- Plain HTML/CSS/JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.
- Fonts self-hosted from Fontsource (SIL OFL, see `assets/fonts/OFL-LICENSE.txt`).
- Security: strict CSP (no inline JS/CSS, no third-party hosts), HSTS, nosniff, frame-deny, referrer and permissions policy in `_headers` and `vercel.json`. JSON data files are validated before use and rendered with `textContent` only.
- Accessibility: semantic landmarks, skip link, visible focus, keyboard tabs and menu (Escape closes), labelled form fields with inline errors, count-ups announce the final number only, all motion off under `prefers-reduced-motion`. Axe (WCAG 2 A/AA): no violations.
- Live open/closed status in Central Time from `data/hours.json`: the owner edits one file.

## Before going live
- Photos are customer/owner shots from Google Maps: swap for the business's own before launch.
- Confirm everything marked Guess / Confirm / Demo on the page.
- Wire any form to a real endpoint and add its host to `connect-src` / `form-action`.
