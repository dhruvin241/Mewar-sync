<p align="center">
  <img src="MewarSync-Demo/thumbnail.png" alt="Mewar Sync" width="560" />
</p>

<h1 align="center">Mewar Sync</h1>

<p align="center">
  A bahi-khata, stockroom and showroom in one app, for the artisans of Udaipur.<br/>
  <a href="MewarSync-Demo/video/MewarSync-preview.mp4">▶ Watch the 20-second preview</a>
</p>

<p align="center">
  <a href="https://github.com/dhruvin241/Mewar-sync/actions/workflows/tests.yml"><img src="https://github.com/dhruvin241/Mewar-sync/actions/workflows/tests.yml/badge.svg" alt="Tests" /></a>
</p>

---

## Why we made this

If you walk into a pichwai or miniature painting workshop in Udaipur, the accounts are usually in a red cloth **bahi-khata**. Who owes money (**udhaar**) is mostly remembered, and stock is counted by looking at the shelf. It works, until a busy season comes and things start slipping.

Tourists have the opposite problem. They want to buy from the person who actually made the piece, but in the old city it's hard to tell a real workshop from a shop selling machine prints.

So Mewar Sync does two things:

- **Artisans** get a simple place to write down sales and expenses, keep track of udhaar, keep stock in step with what they sell, print statements and put their work in a public gallery.
- **Visitors** get a map of Udaipur's palaces, lakes and bazaars with real artisans' workshops pinned on it. They can open an artisan's profile, message them, use the translator, and ask the AI if a piece looks hand-painted.

We kept the look light and quiet, with a few Udaipur touches: a sun-in-jharokha logo, thin gold lines, and a jaali pattern in the background that you'll only notice if you look for it.

---

## Screens

**Artisan overview.** The day at a glance: today's galla (cash that actually came in), money still to collect, money still to pay, stock that's running low, a cash-flow chart and recent entries.

![Artisan overview](MewarSync-Demo/screenshots/01-artisan-overview.png)

**New entry.** Sales, stock purchases, expenses and personal money all go through the same form. The total updates as you type, it shows how much of the item is left in stock, and you choose "paid now" or "udhaar, pay later".

![New ledger entry](MewarSync-Demo/screenshots/02-new-ledger-entry.png)

**Udhaar.** What customers owe you and what you owe suppliers are kept in two separate lists. When someone pays, you mark it settled and it moves into today's cash. Pressing the button twice won't count it twice.

![Udhaar](MewarSync-Demo/screenshots/03-udhaar-credit.png)

**Inventory.** Stock value at cost, what's running low or finished, and what was bought versus made in the workshop. A sale takes stock out on its own, and a stock purchase adds it back.

![Inventory](MewarSync-Demo/screenshots/04-inventory.png)

**Reports.** Pick today, this week, this month or your own dates. You get money in, money out, profit and a running-balance statement you can print or download as CSV.

![Reports](MewarSync-Demo/screenshots/05-reports.png)

**Heritage map (visitors).** Palaces, markets and workshops on one map, with ticket prices, a trip-cost planner, an audio guide and suggested things to do.

![Heritage map](MewarSync-Demo/screenshots/06-visitor-heritage-map.png)

**A workshop on the map.** Tap a pin to see the artisan, get directions, open their profile or send them a message.

![Artisan workshop on the map](MewarSync-Demo/screenshots/07-artisan-workshop-on-map.png)

**Artisan directory.** Browse by craft, look through an artisan's pieces, like their work and start a chat.

![Artisan directory](MewarSync-Demo/screenshots/08-artisan-directory.png)

---

## Who can do what

| Account | What they get |
| --- | --- |
| Artisan | Overview, ledger (business and personal), inventory, udhaar, reports, gallery, Scan to list, messages, settings |
| Visitor | Map, artisan directory and profiles, messages, translator, authenticity check, settings |
| Admin | Picks the photos shown for heritage sites and markets |

You choose artisan or visitor when you sign up, and that's fixed. There's no button anywhere in the app that makes you an admin.

---

## Things worth knowing

**The ledger is strict about money.** Amounts are checked down to the paisa. Zero, negative or nonsense amounts are rejected with a message instead of being quietly "fixed". If you edit or delete a sale, the stock goes back on the shelf, so the books and the stockroom always match.

**You can't sell the same piece twice.** If two sales race for the last item, only one goes through.

**Scan to list.** Take a photo of a piece and the AI suggests a title, a short story and a price. The artisan checks and edits all of it before anything is published.

**Voice entry** is built but switched off for now (`VITE_ENABLE_VOICE`). You say something like "2 pichwai bechi 6000 mein" in Hindi, Mewari or English and it fills in a draft. Nothing is saved until you confirm.

**For visitors:** entry fees and timings on the map, a few Mewari phrases, a trip-cost estimate, chat with read receipts, and a translator for English, Hindi, Marwari and Mewari. The authenticity check gives an opinion only, and the app says clearly that it's not a certificate.

**Help assistant.** There's an AI guide inside the app that explains how to use each screen.

**Languages.** Menus are available in English, Hindi and Marwari.

**AI never touches the books by itself.** Every AI answer (drafts, descriptions, prices, opinions) is shown to a person first.

---

## How it's put together

```
Browser (React + Vite)  ───▶  Firebase Auth + Firestore  (locked down by firestore.rules)
        │
        │ signed-in requests only
        ▼
API server (Node + Express)  ───▶  Google Gemini (AI)
   checks who you are, your role,
   rate limits, and the AI's answers

Photos: Cloudinary      Maps: OpenStreetMap (Leaflet)
```

- **Front end:** React 19, Vite, Tailwind, Leaflet for maps, Recharts for the charts.
- **Data:** every ledger, stock and udhaar record belongs to one artisan, and Firestore itself refuses reads or writes from anyone else.
- **Sales and stock are saved together.** Either both save or neither does. Each entry has its own one-time ID, so a retry or a double tap can't create a copy.
- **API server:** the only place the Gemini key lives. It checks who's calling and what role they have (only artisans can turn speech into ledger entries, for example), limits how often people can call it, and checks the AI's reply before it reaches the app.

---

## Running it on your machine

You'll need **Node 22.18 or newer** (the server runs `.ts` files directly), a Firebase project, and optionally a Gemini key and a Cloudinary account.

```bash
git clone https://github.com/dhruvin241/Mewar-sync.git
cd Mewar-sync
npm install
cp .env.example .env     # then fill in your own values
npm run dev              # API on :8787, app on http://localhost:3000
```

What goes in `.env`:

| Setting | What it's for |
| --- | --- |
| `GEMINI_API_KEY` | AI features. Leave it out and those features just say "not available"; everything else still works. |
| `VITE_FIREBASE_*` | Your Firebase web app settings (from the Firebase console). |
| `VITE_CLOUDINARY_CLOUD_NAME`, `VITE_CLOUDINARY_UPLOAD_PRESET` | Photo uploads. |
| `VITE_ENABLE_VOICE` | Set to `true` to show voice entry. |
| `PORT` | API port, 8787 by default. |

Don't want to touch a real Firebase project? Uncomment the emulator lines at the bottom of `.env.example`, set `AI_PROVIDER=mock` for fake AI answers, and run `npm run emulators` in another terminal.

Other useful commands:

```bash
npm run build            # production build
npm start                # serve the build + API
npm test                 # unit and API tests
npm run test:rules       # Firestore rules tests (uses the emulator)
npm run test:integration # data-layer tests against the emulators
npm run test:e2e         # browser tests with Playwright
```

### If something goes wrong

These are the errors people usually hit the first time, and what they mean:

| You see | What to do |
|---|---|
| `Unknown file extension ".ts"` when the server starts | Your Node is too old. The server runs TypeScript directly, which needs Node 22.18 or newer. Run `node -v` to check (or `nvm use`, the repo has an `.nvmrc`). |
| `FIREBASE_PROJECT_ID (or VITE_FIREBASE_PROJECT_ID) must be set…` | `.env` is missing or the Firebase lines are still the placeholder values. Copy them from Firebase console → Project settings → Your apps. |
| `Port 8787 is already in use…` | Another copy of the API is still running. Close it, or put a different `PORT=` in `.env`. |
| "AI features are not available right now" in the app | `GEMINI_API_KEY` isn't set. That's fine for trying things out; the ledger, stock and map all work without it. For fake AI answers locally, set `AI_PROVIDER=mock`. |
| Photo upload fails | Fill in `VITE_CLOUDINARY_CLOUD_NAME` and an **unsigned** upload preset in `VITE_CLOUDINARY_UPLOAD_PRESET`. |

---

## Security and tests

- Ledgers, stock, udhaar and messages are private to their owner. A chat is only visible to the two people in it.
- Nobody can make themselves an admin, and a product can't mark itself "verified". Only an admin can do that.
- Every write is checked twice, once in the app and again in the database rules, for allowed fields, types and ranges.
- Printed reports and CSV downloads are cleaned so a product name can't sneak in code or spreadsheet formulas.
- In production the server sends strict security headers (Content Security Policy, no framing).

Tests cover each layer: money and udhaar logic, the API (sign-in, roles, limits, errors), the database rules (one artisan can't read another's data), the data layer (oversell races, stock going back on edit/delete), and full browser runs on screens from 360 px phones to 1920 px desktops.

The full security review, with what was found and fixed and what's still open, is in [`docs/AUDIT_REPORT.md`](docs/AUDIT_REPORT.md).

---

## Where things live

```
App.tsx               app shell, routing, sign-in states
components/ui         buttons, forms, dialogs, cards, toasts
components/layout     sidebar, toolbar, error screens
components/Artisan    overview, ledger, inventory, udhaar, reports, gallery, scan to list, settings
components/Visitor    heritage map, directory, profiles, product view
lib/                  the business rules: money, ledger, inventory, voice, dates
services/             Firebase, data access, API client
server/               API server: sign-in checks, roles, AI, security headers
firestore.rules       database access rules
tests/                unit, API, rules, integration and browser tests
MewarSync-Demo/       screenshots and the preview video
```

---

## A few words used here

| Word | Meaning |
| --- | --- |
| Bahi-khata | The traditional cloth-bound account book |
| Udhaar | Credit, money to be paid later |
| Galla | The cash box. "Today's galla" is the cash that came in today |
| Jharokha | A carved overhanging window (it's in the logo) |
| Jaali | Carved stone lattice (it's the faint background pattern) |
| Khamma Ghani | A respectful Mewari greeting |

<p align="center"><i>Khamma Ghani. Made for the artisans of Mewar.</i></p>
