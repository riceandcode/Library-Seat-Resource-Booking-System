# ApexLib — Library Seat & Resource Booking System

A single-file, educational web app for the CA1 problem statement:
**"Library Seat & Resource Booking System — visual seat map, slot booking,
automatic seat release, and an administrator dashboard."**

Everything — markup, styling, and logic — lives in **`index.html`**. No
build step, no npm install: open the file or deploy it as-is to GitHub
Pages.

## Stack

- **Tailwind CSS** via the CDN script (JIT, configured inline for the
  dark luxury palette).
- **Three.js r160** loaded as an ES module (via an import map) for the 3D
  spatial preview — isolated in its own `<script type="module">` block so
  it can't block or break the rest of the app if WebGL isn't available.
- **Lucide Icons** and **canvas-confetti**, both via CDN.
- **Vanilla JavaScript (ES6+)** with `localStorage` as the persistence
  layer — see the `DB` object in `index.html` for every read/write.

## Feature map → rubric

| Requirement | Where it lives |
|---|---|
| 2D interactive seat floor map, 3 zones | `renderZoneMap()` — status dot, power/monitor icons, click-to-book |
| 3D spatial preview | isolated module script — OrbitControls drag/zoom + raycaster hover highlight |
| Booking modal (name, reg ID, email, duration) | `#booking-modal` + `DB.book()` |
| Live countdown / auto-release | `engineTick()`, runs every second — see inline comments above it |
| Check-in / end session early | "End Early" button on the My Session tab → `DB.releaseSeat(id,'manual')` |
| Digital pass + confetti + QR | `showPass()` + `fireConfetti()` + `qrSvg()` (deterministic pseudo-QR, decorative — not a scannable real QR since no external QR library is used) |
| Print/Save PDF | `window.print()`, scoped via the `@media print` rule to just the pass card |
| Admin analytics cards | `renderAdmin()` — total seats, occupancy %, active timers, cumulative released count |
| Emergency floor control | Free Up / Mark Maintenance / Extend +15m buttons per seat row |
| Audit log + CSV export | `renderAuditTable()` + the Export CSV button (client-side CSV blob) |

## Data model (localStorage keys)

- `apexlib_seats_v1` — 24 seats (Zone A ×10, B ×8, C ×6), each with a
  `status`: `available | booked | occupied | maintenance`.
- `apexlib_bookings_v1` — every booking ever made, with `startTime`,
  `expiresAt`, and a `status` of `active | released | checked_out_early`.
- `apexlib_audit_v1` — the full audit trail shown in the admin log.
- `apexlib_stats_v1` — a running counter of auto/manual releases (kept
  separate from live seat state so the "Released Seats" stat survives a
  seat being re-booked).

On first load the app seeds itself with 24 seats: 3 already booked (one
expiring in minutes, so you can watch the auto-release fire live), 2
manually marked occupied, and 1 under maintenance.

## Status color logic

- **Green (available)** — open to book.
- **Amber (booked)** — an active session with a live countdown; pulses,
  and turns red-tinted once under 5 minutes remain.
- **Red (occupied)** — administratively marked occupied (e.g. walk-in
  use), no timer attached.
- **Grey (maintenance)** — taken out of service by the librarian desk.

## Running locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Double-clicking `index.html` also works in most browsers since there's
no server-side code.

## Deploying to GitHub Pages

```bash
git init
git add .
git commit -m "ApexLib: library seat & resource booking system"
git branch -M main
git remote add origin https://github.com/riceandcode/Library-Seat-Resource-Booking-System.git
git push -u origin main
```

Then in the repo: **Settings → Pages → Build and deployment → Source:
Deploy from a branch → `main` / `(root)` → Save.** Live in a minute or two
at `https://riceandcode.github.io/Library-Seat-Resource-Booking-System/`.

## Access

Librarian dashboard passcode (demo gate only, not real auth):

```
librarian2026
```

## Notes for the viva

- The over-registration/auto-release guard is `engineTick()` plus
  `DB.book()` / `DB.releaseSeat()` — walk through those three functions
  together, they're the whole seat lifecycle.
- Open DevTools → Application → Local Storage during a demo to show the
  seat/booking records updating live as you interact.
- The countdown UI is split into a cheap per-second text/ring update
  (`updateVisibleCountdowns()`) versus a full re-render
  (`renderZoneMap()` / `renderAdmin()`), which only runs when a seat's
  status actually changes — worth mentioning if asked about performance.

## Deployment limitations

Seat data is local to one browser. This prototype cannot guarantee exclusive bookings across devices or enforce administrator permissions. A production system needs transactional server-side bookings, authentication and a real scannable pass.
