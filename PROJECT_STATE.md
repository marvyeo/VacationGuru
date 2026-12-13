# VacationGuru — Project State

> **Next chat name: `VacationGuru ver 8`**
> Claude: your FIRST reply in a new chat must start with "Rename this chat to: **VacationGuru ver 8**" (you can't rename chats yourself). In your first commit this session, bump the number here by 1.

**State version:** 3 (ver 1 written 2026-10-20 in "Life Plan Roadmap ver 2"; moved into the repo 2026-10-22 by "Life Plan Roadmap ver 3")
**Where this lives:** `PROJECT_STATE.md` in the repo. New chats `git pull` and read it; no uploads needed.
**Project status:** Perth trip (2–8 Nov 2026) done. **Jeju trip (27–30 Dec 2026) is being planned**: `imports/jeju-2026.json` ready to import (ver 6).

## ⚙ Session Rules (every chat that works on this app follows these)

**1. Pick the cheapest model that can do the job.** At the start of every session Claude names the model it recommends and the estimated size (below). If the chat is on a pricier model than needed, Claude says so before starting.

| Model | Use for |
|---|---|
| **Haiku** | State-file edits, text or label changes, small data packs, lookups, "where is X" questions |
| **Sonnet** (default) | Features, bug fixes, refactors, data processing (e.g. novel volumes, PullList), most app work |
| **Opus** | Only for new-app builds, cross-app architecture, or a bug Sonnet has failed on twice. Claude says why before using it |

**2. Every push updates this file in the same commit.** No exceptions, including PR branches and one-line fixes.
- `git pull` before starting, so you build on the latest state.
- Add a dated line to the change log (what changed and why, in plain words) and update any section the change made wrong.
- If a session ends without a push, nothing changes here.

**3. Size the work first, and plan the pause points.**
- Before starting, Claude lists the steps and sizes the job: **S** (under ~20k tokens), **M** (~20–60k), **L** (over ~60k).
- **M and L jobs are split into checkpoints.** Each checkpoint ends with a commit and a state update, so a cut-off session loses nothing.
- **Pause** when usage is around half the window, when the chat has grown long (heavy file reads, ~30+ turns), or before a step that won't finish in what's left. Claude can't see the remaining credit directly, so on L jobs it asks Marvin to check usage at each checkpoint.
- **On pause,** Claude writes a `▶ RESUME HERE` block at the top of this file: what's done, the exact next step, branch and files, and the first command to run. It also gives Marvin a one-line restart prompt ("Continue <App> ver X from RESUME HERE"). The next session starts from that block and deletes it once the step is done.

**4. Chat naming.** Use the **Next chat name** line at the top of this file; tell Marvin in the first reply, then bump it.

**5. Never assume distances or travel times.** Check a real source (map or routing service) before writing any distance, drive time or taxi fare into a trip file. If a check is not possible, write "not checked" in the stop note and tell Marvin. (Rule from Marvin, 2026-12-09. Naver and Kakao Maps and the common routing sites are blocked from the cloud container, so Marvin checks in Naver Map unless the network is opened.)

---

## 0. Instructions for the New Chat (read first)

1. Read this whole file before doing anything.
2. Ask Marvin where the current `index.html` is (see Section 2). Do not rebuild from scratch unless he says the file is lost. Once found, commit it here.
3. Ask which job he wants:
   - **A. Close out Perth:** lock the trip and run the ratings pass.
   - **B. Plan a new trip:** use the skeleton builder from Perth.
   - **C. Deploy and integrate:** GitHub Pages, plus `upcoming[]` for Life Plan.
4. Bring decisions that affect other apps (schema, `upcoming[]`, Drive filenames) back to the **Life Plan Roadmap** chat.

---

## 1. What VacationGuru Is

A single-file trip planner (vanilla JS, Tailwind CDN, Playfair Display and Inter fonts, deep slate navy with warm sand palette, "travel journal" look). It is part of Marvin's Life Plan app ecosystem.

**Features built (original build chat, Sept–Oct 2026):**
- **Trip lifecycle:** Planning → Active → Locked.
- **Day-by-day itinerary:** typed stops (accommodation, dining, activity, transport, booking) with time, notes, cost, link and rating.
- **Bookings tracker:** confirmation number, cost, deadline and booked flag, with deadline urgency badges.
- **Lock mechanic:** locking a trip triggers a post-trip ratings pass. Locked trips are read-only reference data; ratings and actuals notes stay editable.
- **Build from skeleton:** a new trip inherits tags, budget tier and highly rated stops from a locked trip.
- **Google Drive sync:** shared OAuth Client ID `669494100250-gvromuq72r7j0djmkd4vdbdq5damncj7.apps.googleusercontent.com`, scope `drive.file`, file `vacationguru-data.json`.
- **Booking details (added 2026-10-23, data v2):** each booking has a category (flight, stay, car rental, activity, other), booking reference, booked via (Direct, Trip.com, Agoda, Klook or free text), pax covered and cost. Flights add carrier and seats.
- **Start and end times:** every itinerary stop has Starts and Ends times (e.g. flight departs and arrives).
- **Linked bookings:** a stop can link to one or more bookings and shows their cost, source, pax, reference and seats underneath.
- **Checklist tab:** grouped to-do items with optional due dates. Undone items with a due date feed `upcoming[]`. New trips copy the checklist from a skeleton, with everything unticked.
- **Timeline layout (2026-10-23):** start time on the left, then end time and duration (e.g. `5h 15m`). A stop with no end time shows `~end` and `~duration` inferred from the next stop. Day headers show an optional day title.
- **On-the-day spend:** a stop's cost field is now "Spend" (extra money on the day). Stops linked to a costed booking show a "＋ Add on-the-day spend" prompt until a value is entered (0 dismisses it). Summary shows it as "On-the-day spend".
- **More stop types:** shopping and rest, alongside stay, dining, activity, transport, booking.
- **Import (2026-10-23):** Import button on the trips list. Paste JSON or choose a .json file. Format `vacationguru-trip` v1, with trip, days, stops, bookings and checklist. Stops link to bookings by matching words in booking titles. If the trip `id` already exists, choose Update itinerary (keeps bookings, checklist, notes) or Import as new copy. The modal has a copyable prompt to give Claude when designing a trip.
- **Menu photos (2026-10-24, ver 4):** the stop modal has a "Menu photos" section (existing stops only; not on locked trips). Photos are resized in the browser (max 1600px, JPEG 0.8) and uploaded to a Drive folder `VacationGuru Menus` (found or created by name; id kept in `D.menuFolderId` in the data file). Stored as `stop.menuImages = [{ fileId, name }]`. A "🍽️ Menu (n)" button on the itinerary row opens a gallery; tap a photo for full size. Remove = Drive trash. Each photo is also kept in the device's Cache API (`vg-menus`) so menus open with no signal on the device that uploaded or viewed them; other devices need Drive connected the first time. Skeleton copies start with no menu photos (so a trash on one trip can't break another).
- **Food tab (2026-10-24):** its own tab between Itinerary and Bookings, listing every Dining stop grouped by day (time, notes, link, linked bookings, spend, rating, menu button). It is a view over the same stop objects, so an edit in the Food tab or the Itinerary shows in both. "+ Food place" asks for a day, then opens the stop form preset to Dining.
- **PDF menus (2026-10-24):** the Menus section accepts photos and PDFs together. PDFs upload unchanged (max 20 MB), show as "📄 Open PDF" in the gallery (opens in a new tab), and are cached per device like photos. `menuImages` entries now carry `mime`; older entries without it are treated as JPEG.
- **Cross-tab links (2026-10-24, data v3):** one booked/paid flag is shown everywhere. A checklist item can link to a booking (`item.bookingId`): ticking it marks the booking booked/paid and ticking the booking ticks the item (the item's checkbox does not change a locked trip's bookings). Stops linked to an unbooked booking show "⚠ not booked yet" in the Itinerary and Food tabs. Each booking lists where it is used (stops and checklist items). A linked item whose state disagrees with its booking shows an amber "Booking is marked paid / not paid" badge until either is toggled. Deleting a booking removes its links. Summary has a Progress card (bookings booked, checklist done, food places with a menu). Import JSON checklist items accept an optional `booking` (words from a booking title). `migrate3()` linked existing "Pay X" items to bookings without changing any flags.
- **Safe two-way sync (2026-10-28, ver 5):** one `syncNow()` routine reads Drive, compares `updatedAt` with the last agreed version (`vacationguru-sync-meta`), and adopts, pushes or does nothing. Untouched seed data (`D.seed`, `updatedAt: 0`) never pushes and always loses to Drive (an edited seed is saved to backup first). If both sides changed, the newer wins and the other is kept in `vacationguru-backup` (header link "↩ Backup" restores it). Runs after every save, on open, every 45 s while visible, on tab focus and when back online. After the first connect, the next tap anywhere re-opens sign-in (browsers only allow it from a tap). A banner warns about in-app browsers (WhatsApp, Gmail…) where Google blocks sign-in. Scope is now full `drive` so Caroline's account can open the file Marvin shares; the file id is found by name (newest first) and remembered.
- **Export PDF (2026-10-28, ver 5):** "⬇ Export PDF" button in every trip header (also locked trips). Builds a text PDF in the browser with jsPDF 2.5.1 + jspdf-autotable 3.8.2 loaded from cdnjs on first use (preloaded when a trip opens; needs internet once). Contents: header, one table per day (time, type, stop, details incl. linked booking refs, seats and NOT BOOKED flags), bookings table with total, checklist. Built-in fonts are Latin-1 only, so emoji are dropped and arrows become `->` (`pdfTxt`). On phones it opens the share sheet (Save to Files, WhatsApp, Mail), otherwise downloads `<trip-name>.pdf`.
- **Icon:** suitcase glyph in the ecosystem icon set (`marvyeo/LifePlan/design/make_icons.py`).

## 2. Current Facts (updated 2026-10-22)

| Item | Status |
|---|---|
| GitHub repo | ✅ `marvyeo/VacationGuru` created 2026-10-22. Holds `PROJECT_STATE.md` and `CLAUDE.md` only; **no app code yet**. |
| GitHub Pages | ✅ Enabled by Marvin 2026-10-23. Site will 404 until `index.html` is committed. |
| Google OAuth | ✅ Marked done by Marvin 2026-10-23 (To-Do item 2). Not yet tested, since there is no app to sign in from. |
| Drive file | ❌ No `vacationguru-data.json` in Drive. The app has never been signed into or saved. |
| Code | ✅ `index.html` committed 2026-10-23 (uploaded by Marvin). Single file, ~33 KB. Pages should serve it at `https://marvyeo.github.io/VacationGuru/`. |
| `upcoming[]` | ✅ Already in the code: `computeUpcoming()` writes `trip` and `due-date` items at the root of `vacationguru-data.json` on every save. Untested against Life Plan. |
| Data version | ✅ v3 (2026-10-24; v2 on 2026-10-23). `migrate()` upgrades v1 data from localStorage or Drive on load, once. Perth stops were auto-linked to bookings by name. Not yet filled in for Perth: booking references, seats, pax for hotels/car/attractions, end times for stops, checklist due dates. |
| Perth full itinerary | ✅ `imports/perth-2026.json` generated 2026-10-23 from `Perth_2026_V1.pdf` (7 days, 100 stops, 18 linked to bookings). ⏳ Marvin still needs to run Import in the app. Note: the PDF has no Quest stay on 4–5 Nov (Adina all the way to 5 Nov), but the Bookings list does. Checklist item left open. |
| Menu photos | ✅ Built 2026-10-24. Logic tested in Node with a mocked Drive (folder find/create, upload body, stale-folder retry, trash, 401). ❌ **Not yet tried in a real browser or against real Drive.** Image resize, the file picker on iPhone, and the offline cache are untested. |
| Food tab and PDF menus | ✅ Built 2026-10-24. Food tab rendered in Node against `imports/perth-2026.json` (16 dining stops → 16 rows). PDF upload tested with mocked Drive. ❌ Not in a browser. ❌ Drive's multipart upload is documented for files up to ~5 MB; larger PDFs (up to the 20 MB cap) are untested and may need the resumable upload API. |
| Cross-tab links | ✅ Built 2026-10-24; migration, two-way sync, locked-trip guard and import linking tested in Node. ❌ Not in a browser. Perth: the seed marks every booking booked, but the checklist items "Pay Rottnest ferry" and "Pay Jewel Cave" are unticked, so both show the amber mismatch badge until Marvin ticks one side. Marvin should decide which is true (unpaid in the Klook app?). |
| Multi-device sync | ✅ Built 2026-10-28 (ver 5). Merge logic tested in Node against a mock Drive (11 cases: fresh phone, seed edits, conflicts both ways, shared file, stale id, backup restore). ❌ Not in a real browser or with a second Google account yet. Cause of the phone bug: the phone never connected to Drive, so it showed the seed; and a fresh seed stamped "now" would have overwritten Drive. |
| PDF export | ✅ Built 2026-10-28. Generated from the Perth import in Node (7 days, 100 stops, 4 pages) and checked visually. ❌ Not tried in a real browser; the iPhone share-sheet path (it can fall back to a plain download if Safari drops the tap after the library loads) is untested. |
| Caroline access | ⏳ Needs Marvin: (1) Google Cloud Console → OAuth consent screen: add scope `.../auth/drive` and add Caroline's Gmail as a test user; (2) share `vacationguru-data.json` AND the `VacationGuru Menus` folder with her as Editor (Claude can do this via Drive once given her address); (3) she opens the app in Safari/Chrome and taps Connect Drive. Testing-mode consent expires after 7 days, so she may be asked to sign in again. |
| Perth import | ✅ Marvin confirmed `imports/perth-2026.json` was imported into the app (2026-10-24). |
| Ecosystem lessons | ✅ Already in the code: direct Drive `fetch()`, `res.ok` checks, 401 reconnect. ❌ Not yet: PWA files (`manifest.json`, `sw.js`, icons), iPhone redirect sign-in fallback, multi-device merge. |
| Jeju import | ✅ `imports/jeju-2026.json` rebuilt 2026-11-13 (ver 6, second pass): 4 days, 38 stops, 8 bookings (flights, Best Western Jeju Hotel and Singlife insurance marked booked; car/charter, transfers and two attraction tickets unbooked), 18 checklist items with due dates. Checked against the import rules with a script, not run through the app. ⏳ Marvin has NOT imported it yet (he confirmed), so this file replaces the earlier version. Travellers: Marvin, Caroline, Cobae. **Insurance policy number left out on purpose because the repo is public: Marvin types it into the app.** Plan: Day 2 snow (1100 Altitude Wetland) is the only car/charter day; Days 1, 3, 4 are taxi days in the Jeju City cluster. Hello Kitty Island, Forest Safari and Eco Land are optional trip-notes only. |
| Jeju car (2026-12-09) | ✅ **Self-drive rental from Jeju Angelcar for the whole stay, 27 Dec 10:30 to 30 Dec 16:30**, picked up and returned at **171-1 Doryeong-ro, Jeju-si** (in the city, not the airport: taxi to and from the airport on Day 1 and Day 4). International Driving Permit applied for; delivery pending (must arrive before 27 Dec). `jeju-2026.json` is the only Jeju import; the no-car file was deleted. Still unknown: cost, reference, child seat confirmation. |
| Seed data | Perth & Margaret River, 2–8 Nov 2026, 7 days. Travellers: Marvin, Caroline, Cobae (toddler) and a guest adult. |

**Conclusion:** VacationGuru was built but never deployed or used. The Perth trip was planned and paid outside the app. **Never modify the "Caroline & Marvin Life Planner" Google Sheet**; read it only if Marvin asks.

## 3. Perth Trip: Seed Data vs Actual Bookings

As of 16 Oct 2026, the seed data in `index.html` doesn't match the Life Planner sheet. It was never reconciled.

| Booking | In VacationGuru seed | Actual (Life Planner sheet) |
|---|---|---|
| SIA flights (Marvin + Cobae) | SQ213 out 2 Nov 7:20am, SQ226 back 8 Nov 1:50pm, no cost | $1,408 |
| SIA flights (Caroline) | not split out | $908.80 |
| Adina Barrack Plaza, 2–5 Nov | merged with the 7–8 Nov stay | $1,371.41 via Trip.com, deduction 30 Oct |
| **Quest, 4–5 Nov** | ❌ missing | Trip.com, amount not recorded |
| Margaret River Resort, 5–7 Nov | not confirmed | $752.25 via Trip.com, paid 4 Jul |
| Adina Barrack Plaza, 7–8 Nov | merged | $499.37 via Trip.com, deduction 4 Oct |
| Car rental (Ace, Redcliffe; shuttle from T1) | not confirmed | $488.90 via Klook, paid 9 Aug |
| **Perth Zoo** | ❌ missing | $144.02, paid 28 Sep |
| **Rottnest Bus** | ❌ missing | $131.56, paid 28 Sep |
| Rottnest Ferry | not confirmed | via Klook, **not yet paid** |
| Jewel Cave | not confirmed | via Klook, **not yet paid** |

**Itinerary notes to keep:**
- Jewel Cave allows a front carrier only (no prams).
- Leave the hotel by 9:45am on 8 Nov to return the rental car by 10:30am.
- Check which Leeuwin Estate area wineries are toddler-friendly.

**Update 2026-10-20:** Marvin confirmed all Perth bookings and payments are settled outside the app. The table above is kept only as reference for entering actuals later.

## 4. Decision for the Hold Period

Don't deploy VacationGuru for Perth; the trip is fully settled outside the app. **Recommended:** after the trip, enter Perth's actuals once (costs, ratings) and lock it, so it becomes the first skeleton for the next trip.

## 5. To-Do When Resuming

1. ✅ DONE 2026-10-23: `index.html` committed.
2. ✅ DONE 2026-10-23: GitHub Pages enabled and Google Cloud OAuth set up. Still to verify once `index.html` is live: sign-in works from `https://marvyeo.github.io/VacationGuru/`.
3. Apply the ecosystem lessons learned since the build:
   - Use direct `fetch()` calls to the Drive REST API (no `gapi.client.drive` or `discoveryDocs`).
   - Check `res.ok` on every save and load (TV World had a silent-save bug).
   - Handle the 401 token-expiry reconnect.
   - PWA: `manifest.json` with `"id": "/VacationGuru/"` (never `"./"`), network-first `sw.js`, ecosystem icons, iPhone redirect sign-in fallback.
   - Optional: multi-device merge, as in TV World.
4. Perth seed data is already reconciled with Section 3 in the code (Quest, Zoo and Rottnest bus added, Adina stays split). Still to do after the trip: enter the missing amounts (Quest, Rottnest ferry, Jewel Cave), mark the trip Locked, and do the ratings pass.
5. ✅ `upcoming[]` is built (see Section 2). Remaining: confirm Life Plan reads it. Spec for reference:
   - `type: "trip"` for departure dates (priority high within 7 days).
   - `type: "due-date"` for booking deadlines and unpaid items.
   - Recompute on every save, at the root of `vacationguru-data.json`.
5a. **Before 2 Nov, Marvin tries the live app once** (Drive sign-in, Import `imports/perth-2026.json`, add a menu photo to a dining stop, reopen it with Wi-Fi off). Report anything odd to a Sonnet session. Menu photos are untested in a browser.
5b. ✅ DONE 2026-10-24: "sync across the tabs" built as cross-tab consistency (Marvin chose this meaning; two-browser-tab/device live sync was NOT built, the app still syncs to Drive on save or Sync now).
6. **Model:** A and B are Sonnet jobs (M). C is Sonnet (M); only switch to Opus if the old code needs a large rework.

## 6. Change Log

- **ver 5 (2026-10-28, later):** Export PDF button (see Features). Tested in Node only.
- **ver 5 (2026-10-28):** Phone showed old seed data because it never synced. Rewrote sync (see Features, safe two-way sync), full `drive` scope for a shared file, in-app browser warning. Tested in Node with mock Drive only. Next chat name bumped to ver 6.
- **ver 1 (2026-10-20):** Initial state file. Recorded that the app was never deployed, the Perth booking reference, and the hold decision. Perth confirmed settled.
- **ver 2 (2026-10-22):** moved into the new `marvyeo/VacationGuru` repo; added Session Rules and `CLAUDE.md`; PWA checklist added to the resume steps.
- **ver 3 (2026-10-23):** Marvin enabled GitHub Pages and finished the Google OAuth setup. Recorded both. `index.html` is still not in the repo (it was never found), so it is the next blocker. Next chat name bumped to ver 4.
- **ver 3 (2026-10-23, later):** `index.html` uploaded by Marvin and committed. It already has the reconciled Perth seed, `upcoming[]`, direct Drive fetch, `res.ok` checks and 401 reconnect. PWA files and the iPhone sign-in fallback are still missing.
- **ver 3 (2026-10-23, later still):** Booking details (category, reference, booked via, pax, carrier, seats), start and end times on stops, stop-to-booking links, and a Checklist tab. Added `migrate()` so existing Drive data upgrades without loss. Tested in Node against the seed only, not against Marvin's saved Drive file or in a browser.
- **ver 3 (2026-10-23, checkpoint 1 of the second batch):** Timeline layout with durations, on-the-day spend prompt, shopping and rest types, day titles, and a trip Import function with a Claude prompt. Generated `imports/perth-2026.json` from the PDF. Tested in Node (parsing, linking, durations, error messages), not in a browser. Menu images are next (see RESUME HERE).
- **ver 4 (2026-10-24, checkpoint 2 of 2):** Menu photos: upload from the stop modal to a `VacationGuru Menus` Drive folder, in-browser resize, gallery button on the itinerary row, remove to Drive trash, per-device offline cache. Skeleton copies drop menu links. The import "Update itinerary" warning now mentions menu photo links. Removed the RESUME HERE block (step done). Tested in Node with mocked Drive only, not in a browser. Next chat name bumped to ver 5.
- **ver 4 (2026-10-24, later):** Food tab (view over Dining stops, with "+ Food place") and PDF support for menus. Marvin confirmed the Perth import is done. Open question for Marvin: what "sync across the tabs" means (see To-Do 5b). Tested in Node only.
- **ver 4 (2026-10-24, later still):** Cross-tab consistency (Marvin's pick for "sync across tabs"): checklist↔booking link with two-way ticking, "not booked yet" warnings on stops, "Used in" on bookings, Progress card on Summary, import `booking` field, data v3 migration. Next chat name stays ver 5. Tested in Node only.
- **ver 6 (2026-11-12):** Added `imports/jeju-2026.json` for the Jeju trip (27–30 Dec 2026, toddler, snow, Japanese food), same shape as Perth. Not run through the app. Next chat name bumped to ver 7.
- **ver 6 (2026-11-13):** Rebuilt `imports/jeju-2026.json` with booked flights, hotel and insurance, new places (Halla Arboretum, Sumokwon Theme Park, Nohyeong Supermarket media-art exhibition, Dongmun Market), cafes, bakeries, pasta and pizza, and a car-vs-taxi decision in the trip notes. Not run through the app. Next chat name stays ver 7.
- **ver 6 (2026-11-13, later):** `jeju-2026.json` now has a nap of at least 2 hours from about 14:00 each day (Day 1 after check-in, Day 4 via late check-out/day room/car fallback), a Yongduam stop on Day 3 and a nap-plan checklist item. Not run through the app.
- **ver 6 (2026-11-18):** Jeju split into two imports: `jeju-2026.json` (WITH car: Day 2 1100 Altitude Wetland by rental/charter) and `jeju-2026-nocar.json` (taxis only; DELETED 2026-12-09: Sumokwon moved to Day 2, Day 3 adds Jungang Underground / Chilseong-ro / Tapdong shopping stroll, no car booking, IDP or snow-road checklist items). Shopping map shown in chat only. Not run through the app.
- **ver 6 (2026-11-20):** Perth moved to 5-12 May 2027 (original 2-8 Nov 2026 never happened). New `imports/perth-2027.json` (id `perth-2027`): same 7 days and 100 stops on 5-10 May and 12 May, plus a blank spare day on 11 May because the new window is 8 days. Trip is probably locked in the app (no Edit, no unlock), so it imports as a new trip; bookings, checklist and notes stay on the old trip. Not run through the app.
- **ver 7 (2026-12-09):** Marvin booked the Day 2 car with Jeju Angelcar. `jeju-2026.json`: car booking marked booked and renamed, checklist reworded to "confirm the Angelcar details", overdue due dates moved to 12-12 / 12-15 / 12-20. Not run through the app. Next chat name bumped to ver 8.
- **ver 7 (2026-12-09, later):** Jeju rental is self-drive, 27 Dec 10:30 to 30 Dec 16:30. `jeju-2026.json` now uses the car every day (taxis replaced), Day 1 pickup 10:30, Day 4 return by 16:30 with the nap moved to 13:30-15:30 and leave hotel 16:00, airport transfers booking removed, trip notes and checklist rewritten, IDP item reworded to "collect when delivered". Links checked with a script; not run through the app.
- **ver 7 (2026-12-09, later still):** Marvin confirmed the car is picked up and returned at 171-1 Doryeong-ro (city office). `jeju-2026.json` now says "rental car all trip" in the name, trip notes and day titles; Day 1 adds a taxi from the airport to the office before the 10:30 pickup; Day 4 returns the car by 16:30 then a taxi to the airport. Deleted `jeju-2026-nocar.json` as Marvin asked. Links checked by script; not run through the app.
- **ver 7 (2026-12-09, last):** Added Session Rule 5: never assume distances or travel times. Jeju times and fares in `jeju-2026.json` (airport to car office, office to hotel, Day 4 16:00 departure) are NOT route-checked yet.
- **ver 7 (2026-12-12):** Reordered `imports/perth-2027.json` so the Margaret River Farmers Market (Saturdays only, 07:30-11:30, per the official tourism site) lands on Sat 8 May. New order: Wed 5 fly in; Thu 6 Zoo and Kings Park; Fri 7 drive to Margaret River (old Saturday, arrive 15:35); Sat 8 market, Jewel Cave, Glenarty Road, Boranup (shifted +1h after the market); Sun 9 drive back via Bunbury and Fremantle (Fremantle Markets are open Fri-Sun, so Sunday now works; Monday would have been closed); Mon 10 Rottnest; Tue 11 spare; Wed 12 fly home. Consequences for bookings made outside the file: Margaret River Resort becomes Fri 7 to Sun 9, Adina moves from 3+2 nights to 2+3, the Rottnest ferry moves from Fri 7 to Mon 10, Jewel Cave tour time moves. Sunday 9 May is Mother's Day. Drive times were carried over from the old plan and NOT route-checked. Not run through the app: import with "Update itinerary".
- **ver 7 (2026-12-12, later):** Perth 2027 re-laid out on `main` (Marvin: CBD 1 day at the start, Margaret River and Fremantle later, extra Fremantle day, end in CBD; he chose "Layout 1" to keep the Saturday market). Wed 5 CBD arrive; Thu 6 drive to Margaret River (resort Thu-Sat, 2 nights); Fri 7 Jewel Cave, Glenarty Road, Boranup; Sat 8 farmers market (07:30-11:30) then Bunbury, Fremantle Markets (open Fri-Sun), check in Fremantle; Sun 9 Fremantle day (ideas only, Mother's Day, book dinner); Mon 10 Rottnest from Fremantle; Tue 11 CBD Zoo and Kings Park (Adina 1 night); Wed 12 fly home. NEW bookings needed: Fremantle accommodation Sat 8 to Tue 11 (3 nights); Adina becomes Wed 5 (1 night) plus Tue 11 (1 night); resort moves to Thu 6 to Sat 8; Rottnest ferry Mon 10; Jewel Cave Fri 7. Travel times NOT route-checked; Fremantle venues not chosen. Not run through the app.
- **ver 7 (2026-12-12, hotels):** Marvin booked all four Perth 2027 hotels: Adina Barrack Plaza 5-6 May and 10-12 May (Trip.com), Margaret River Resort 6-8 May (Trip.com), Quest Fremantle 8-10 May (Agoda). `perth-2027.json` now matches: Quest checkout is the morning of Mon 10 (before the 09:30 Rottnest ferry; bag storage not checked), Mon 10 evening checks in at Adina CBD, so Tue 11 starts from Adina (the Fremantle transfer was removed). Added a `bookings` list (4 hotels, booked, via Trip.com/Agoda) for a fresh import; Update itinerary ignores it, so enter these in the Bookings tab if they are not there. References and costs not recorded.
- **ver 7 (2026-12-12, Jeju check):** Verified by web search and updated `jeju-2026.json`: K-ETA exemption covers all of 2026 for Singapore passports (the 2027 extension is only in news reports); the e-Arrival Card is valid only within 72 hours before arrival, so submit 24-26 Dec (was due 20 Dec); Sumokwon and Nohyeong Supermarket both 09:00-19:00 with last entry 18:00 (Nohyeong: stroller restricted, under 36 months free); rental needs a physical book IDP, passport, Singapore licence and a credit card in the driver's name. Restaurant hours, drive times, ticket prices and the 1100 road status are still NOT checked. Overdue checklist dates reset to 14-24 Dec.
- **ver 7 (2026-12-12, Jeju revamp):** `jeju-2026.json` rebuilt around Marvin's lists. Day 2: Gyulhyanggi tangerine picking (1100-ro), Halla Arboretum, Susuram lunch, nap, Lotte Mart/E-Mart, Nohyeong Supermarket lights 17:15, Nomore Blues dinner. Day 3: east-coast bakery run (Audrant in Hamdeok, London Bagel Museum in Gujwa, Seogwipean Bakery in Seongsan), nap in the car, optional Jungang Underground / Nuwemaru stroll, 88 Pork dinner. Day 4: Dongmun Fish Market, Abebe Bakery (next to Dongmun Market), check out, sushi lunch, nap, return car. Food slots cover pasta, ramen, katsu, rice bowl (Susuram), pizza, black pork, sushi, each with alternatives in the stop note. Sumokwon, Yongduam and the 1100 Wetland stop dropped (Wetland kept as an optional add-on note). RISKS: ALL drive times (esp. the three east-coast cafes) NOT checked; Halla Arboretum winter flowers NOT confirmed; Nuwemaru Street location not found; E-Mart/Lotte Mart may be closed Sun 27 Dec (4th Sunday, unconfirmed); Gyulhyanggi picking season must be confirmed by phone. Not run through the app.
- **ver 7 (2026-12-12, Camellia Hill):** Day 2 of `jeju-2026.json` now uses Camellia Hill (Seogwipo side) instead of Halla Arboretum. Marvin checked drive times in a map app: hotel to Gyulhyanggi 10 min, Gyulhyanggi to Camellia Hill 40 min, Camellia Hill to hotel 40 min, Camellia Hill to Susuram about 50 min. Day 2: 08:50 drive, 09:00 picking, 10:00 drive, 10:40 Camellia Hill (winter hours 08:30-18:00, about 12,000 KRW, about 9,000 online), 12:00 drive back, 12:45 lunch at Katsu Ku (Susuram now an alternative), nap 14:15-16:15, mart 16:30, Nohyeong lights 17:15, Nomore Blues 18:30. 1100 snow add-on dropped. Added a Camellia Hill ticket booking and checklist item. Still unchecked: Katsu Ku to hotel, and all Day 3 and Day 4 drive times.
- **ver 7 (2026-12-13, Jeju Day 1):** Day 1 reworked per Marvin: early check-in granted means a 30-minute freshen-up before lunch, otherwise straight to lunch; after lunch E-Mart Sinjeju to stock up BEFORE check-in; coffee stop removed; dinner is TBD (Yunok ramen kept only as a placeholder; all food places to be reviewed together at the end). Night-sight search found only: Iho Tewoo Lighthouse, Sanji Stream lights and fountain, Dongmun night market, no December light festival; none added to the file.
- **ver 7 (2026-12-13, shuttle):** Marvin says Jeju Angelcar runs an airport shuttle (page `jejuangeltour.com/guide/shuttle?lang=en`, not reachable from the cloud container). Day 1 airport-to-office and Day 4 office-to-airport legs now use the shuttle (taxi kept as the Day 4 fallback). Shuttle details come from third-party listings (Gate 5, boarding area 5 bay 14, 5-10 min, every 20 min 07:40-22:00) and the Day 4 return shuttle is NOT confirmed. Checklist item added due 16 Dec.
- **ver 7 (2026-12-13, return shuttle):** Marvin supplied the Angelcar office departure timetable (office to airport): :00, :20, :40 each hour except 11:00/11:30 and 17:00/17:30. Day 4 now takes the 16:40 shuttle (17:00 if the car return runs over; avoid 17:30). The airport-to-office timetable for 27 Dec is still missing, and so are the boarding spots and ride time.
- **ver 7 (2026-12-13, Day 2 breakfast):** Day 2 breakfast set to Mother Bakery at Marvin's request; no web listing found, so address, hours and drive time are unchecked (hotel breakfast kept as fallback). Checklist item due 16 Dec.
- **ver 7 (2026-12-13, Day 3):** Mother Bakery (Day 2 breakfast) is at 103 Doryeong-ro, Yeon-dong (Korean 어머니 빵집); hours unchecked. Day 3 rebuilt with Marvin's drive times: hotel to Audrant 40 min, Seogwipean Bakery to hotel 1 h 08. Breakfast at Audrant 09:00, Hamdeok Beach stroll max 1 h, London Bagel Museum as a food stop (Gimnyeong Beach / Bijarim Forest optional, Manjanggul skipped), Seogwipean lunch, leave 13:30 so the car nap plus parked-car continuation gives about 2 h. Seongsan Ilchulbong climb skipped (stairs, 1-1.5 h). Hamdeok to Gujwa and Gujwa to Seongsan drives still unchecked.
- **ver 7 (2026-12-13, Donghwa Village):** Day 3 changed per Marvin: Hamdeok beach stroll cut to 30 min (winter), then 30 min drive to Songdang Donghwa Village (Starbucks The Jeju Songdang Park R inside, 09:00-20:00), 30 min drive to Seogwipean Bakery for lunch (about 12:35), then home. London Bagel Museum is off the timeline (only a note). Total Day 3 driving about 2 h 50. What else is in the village is unchecked.
- **ver 7 (2026-12-13, walks and Dongmun drive):** Marvin checked: hotel to Mother Bakery and hotel to Katsu Ku are each a 10 min walk; hotel to Dongmun Market is a 20 min drive. Day 2 breakfast walk leaves about 07:50; lunch at Katsu Ku moved to 12:50 (park at hotel, walk). Day 4: leave 08:15, Dongmun 08:35, Abebe 10:00, drive back 10:25 to be at the hotel 10:45. Still unchecked: Angelcar office to hotel (Day 1) and hotel to office (Day 4, 16:00 departure).
- **ver 7 (2026-12-13, fuel and McDonald's):** Angelcar office to hotel is 5 min (Marvin). Day 4 breakfast is McDonald's near the hotel (7 Noyeon-ro listing, hours unchecked). Petrol station near the hotel NOT found by web search (a 평화로주유소 in Nohyeong-dong is only a URL hint): Marvin to find one in Naver Map. Day 4 departure to the office moved to 15:50 to include refuelling; fuel policy unconfirmed.
- **ver 7 (2026-12-13, McDonald's address):** Day 4 McDonald's is at 903-5 Nohyeong-dong, walkable from the hotel (Marvin); hours and walk time unchecked.
- **ver 7 (2026-12-13, Mitaly):** Papero dropped (kids not welcome); Day 1 lunch is now Mitaly, which could not be found online, so its address, hours and menu are unchecked. Papero also removed from the Day 2 pizza alternatives.
- **ver 7 (2026-12-13, Mitaly name):** Mitaly's Korean name is 미태리 제주노형점 (Marvin). Still no web listing found, so address, hours and menu remain unchecked.
- **ver 7 (2026-12-13, Mitaly walk):** Mitaly is a 13 min walk from the hotel (Marvin). Hours, menu and kid-friendliness still unchecked.
- **ver 7 (2026-12-13, Day 4 sushi):** Day 4 lunch swapped from Uratchacha to Chef's Sushi Story (쉐프의 스시 이야기, 36 Singwang-ro, Yeon-dong, 2nd floor, Catch Table). Hours, kid policy and drive time unchecked; Uratchacha kept as an alternative. Pending: Day 1 ramen lunch (조각가 해물라면 in Aewol) needs Marvin's drive time before the Day 1 times can change.
- **ver 7 (2026-12-13, Day 1 reshuffle):** Day 1 lunch is now the sculptor seafood ramen shop in Aewol (조각가 해물라면 바다보는날 애월해안도로점), Mitaly moved to dinner (walk, 17:45). Early check-in freshen-up stop removed. The drive time to Aewol was NOT supplied, so the 11:00 and 12:30 drives and everything after are placeholders (assume about 1 h 15 min round trip) until Marvin checks Naver Map.
- **ver 7 (2026-12-13, Camellia Hill to Day 1):** Marvin: Aewol is 25 min from the hotel or the Angelcar office; Aewol to Camellia Hill 40 min; Camellia Hill to hotel 40 min. Camellia Hill moved from Day 2 to Day 1 after the Aewol ramen lunch (about 1 h 50 driving on arrival day; drop it if Cobae or the driver is flat). Day 1: hotel 10:45, Aewol 11:20 lunch, Camellia 13:00-14:15, hotel 14:55, nap, E-Mart 16:45, Mitaly 17:45. Day 2 now has an OPEN SLOT 10:15-12:30 (options: Halla Arboretum, 1100 snow, Jungang/Nuwemaru, rest). Camellia Hill ticket booking dated 27 Dec.
- **ver 7 (2026-12-13, Day 2 reorder):** Nohyeong Supermarket moved to right after tangerine picking (10:20). The Gyulhyanggi to Nohyeong Supermarket drive is NOT CHECKED. The open slot is now about 1 hour (11:40) before the 12:50 Katsu Ku lunch, and the evening has nothing between the 16:30 mart run and the 18:30 dinner.
- **ver 7 (2026-12-13, Day 2 drive):** Gyulhyanggi to Nohyeong Supermarket is 10 min (Marvin), so the supermarket starts 10:10. Only Nohyeong Supermarket to hotel is unchecked on Day 2.
- **ver 7 (2026-12-13, duty free):** Day 2 dinner keeps Jaemo Lee Pizza as the labelled backup to Nomore Blues. Added a secondary itinerary for the non-napping adult during Cobae's 14:15 nap: Lotte Duty Free Jeju (83 Doryeong-ro) 14:30, optional Shilla Duty Free Jeju (69 Noyeon-ro) 15:30, back by 16:10. Distances, hours and purchase-collection rules unchecked.
- **ver 7 (2026-12-13, duty free walk):** Lotte and Shilla duty free are each a 10-15 min walk from the hotel (Marvin); the secondary itinerary is on foot (14:20 out, 15:50 back). The walk between the two shops is unchecked.
- **ver 7 (2026-12-13, duty free walks):** Lotte to Shilla duty free is a 15 min walk (Marvin); the Day 2 secondary itinerary timings already allowed for it. No time changes.
- **ver 7 (2026-12-13, 88 Pork):** 88 Pork is a 15 min walk from the hotel (Marvin); Day 3 dinner is on foot, leave 17:45. Its hours and kid policy remain unchecked.
- **ver 7 (2026-12-13, lunch swap and Day 4 afternoon):** Chef's Sushi Story is now Day 2 lunch (12:50), Katsu Ku is Day 4 lunch (11:30, walk). Day 4 assumes late check-out until 13:00 (confirm with hotel): freshen-up 12:40, check out 13:00, final shopping at Chilseong-ro Shopping Town (or E-Mart/Lotte Mart), cafe 'Jejubub bakery' (not found online), car back by 16:30. Nap not placed on Day 4. Chilseong-ro drive time and cafe unchecked. Rice bowl now only via Susuram.
- **ver 7 (2026-12-13, Bub Bakery):** Hotel to Chilseong-ro is 15 min (Marvin). Day 4 cafe is Bub Bakery (bubbakery.co.kr): the site is blocked from the cloud container and no listing was found, so address, hours and the drive from the cafe to the Angelcar office are unchecked.
- **ver 7 (2026-12-13, Bub Bakery hours):** Bub Bakery is open 08:00-21:00 (Marvin; Naver link https://naver.me/FRosQtNu, not openable from the container). Cobae's nap on Day 4 is skipped by choice. Drive from Chilseong-ro to the cafe and from the cafe to the Angelcar office still unchecked.
- **ver 7 (2026-12-13, Day 4 drives):** Chilseong-ro to Bub Bakery 15 min and Bub Bakery to the Angelcar office 5 min (Marvin). Day 4 shopping 13:30-14:35, cafe 14:50-15:50, refuel and return 15:50 (about 20 min margin before 16:30; 16:20 shuttle possible). All Day 4 drives are now checked; petrol station and fuel policy are not.
- **ver 7 (2026-12-13, confirmations):** Marvin confirmed: Aewol ramen shop is at 애월해안로 724, 1층 (same address first given as Chamjoeun), opens 09:00, closed Mondays, kid-friendly; hours and kid policy are no issue for Mitaly, Mother Bakery, Chef's Sushi Story, Katsu Ku, 88 Pork and McDonald's; International Driving Permit obtained; e-Arrival Card planned for 24 Dec; child seat booked; fuel must be returned at the pickup level; shuttle settled (Gate 5, first floor, No. 14 in Area 5, every 20 min except 30 min during staff breaks 11:00-12:00 and 17:00-18:00, minibus after 22:00); returns are attended with the General waiver. Removed the done checklist items.
- **ver 7 (2026-12-13, Jeju imported):** Marvin first used Update itinerary, which kept the old bookings, checklist and name. He then deleted the old Jeju trip and re-imported `jeju-2026.json` fresh (13 Dec). Lesson: use a fresh import when bookings or the checklist change; Update itinerary only replaces the stops. Still to verify in the app: Bookings, Checklist and Day 2 and Day 4 afternoon after the fresh import.
