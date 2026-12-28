# Resti túra · Szeged–Cegléd (2026)

A single-file, zero-build, offline-first **mobile-first Progressive Web App (PWA)** designed as a real-time companion for the annual Hungarian winter train pub crawl (*resti túra*).

This document captures the intent, architecture, exact business rules, caching strategy, testing tools, and a step-by-step checklist so the repo can be adapted cleanly for **December 2027** (or any future route).

---

## 1. Intent & Design Goals

- **Zero dependencies, zero build step:** Everything runs from static files (`index.html`, `sw.js`, `manifest.webmanifest`, and icons) so it deploys effortlessly on GitHub Pages.
- **One-handed mobile UX:** Large tap targets (`40–48px`), fixed 4-tab bottom navigation (`Élő` · `Útvonal` · `Taxi/Jegy` · `Cegléd`), safe-area insets for notched phones, and compact above-the-fold status cards readable on cold winter platforms.
- **Honest offline support without stale-cache traps:** Trains pass through weak-signal rural stretches, yet schedule tweaks can happen on the day of the trip. HTML uses **Network-First with a 3-second timeout** (fresh online, instant cache fallback offline/slow).
- **System theme compliance:** Warm espresso-amber daylight theme (`#faf5ee` / `#3b2314`) and warm OLED-friendly dark theme (`#14100d` / `#1f1914`) via `color-scheme: light dark` and `@media (prefers-color-scheme: dark)` (also prevents Samsung Internet forced inversion).
- **Playful group tracking:** Chronological beer tracker (`Sörméter`) with progressive unlock, extra beer/shot steppers, train-beer reminders, completion badges, and a next-day farewell summary lock screen.

---

## 2. File Structure

| File | Purpose |
|---|---|
| `index.html` | Entire app: CSS (light + dark + print), semantic HTML for all 4 tabs, `?test=1` debug bar, next-day lock screen, and inline vanilla JS state machine. |
| `sw.js` | Service worker (`resti-tura-v14`): Network-First (3s timeout) HTML, Stale-While-Revalidate static assets, strict origin/OK cache guards, immediate activation & cleanup. |
| `manifest.webmanifest` | PWA metadata (`id`, `scope`, `start_url`, `display: standalone`, theme/background colors, icon declarations). |
| `icon.svg` | Vector beer-mug favicon/icon. |
| `icon-180.png` | `180×180` full-bleed PNG for iOS `apple-touch-icon` (Safari requires PNG). |
| `icon-192.png` | `192×192` full-bleed PNG for Android/desktop favicon & install. |
| `icon-512.png` | `512×512` full-bleed PNG for PWA install/splash. |
| `icon-maskable-512.png` | `512×512` safe-zone-padded PNG for Android adaptive circle icons. |
| `README.md` | This documentation. |

---

## 3. Navigation & Tab Layout

Warm **B** card aesthetic merged with **A**'s 4-tab bottom menu:

1. **`Élő` (Live):**
   - Full dynamic hero card (switches automatically between pre-trip countdown, active trip, and completion card).
   - **`Sörméter`** card: 9 chronological monogram buttons (`SZG`, `V1`, `SZT`, `KST`, `KKF`, `KEC`, `NKR`, `V2`, `CEG`) + single-row **`Extra sör 🍺`** and **`Extra tüske 🥃`** steppers.
   - **Next-train-only delay stepper** (`Késés · csak IC XXX`) with `−5` / `+5` / `0-ra állít`.
   - **Contextual reminder card** (`#live-context-card`): ticket reminder before departure, train-beer reminders (`IC 715` & `IC 723`), Kistelek taxi-order reminder, and red Kiskunfélegyháza tight-margin warning.
   - **Concert countdown pill** (jumps to `Cegléd` tab).
   - Quick external links (`MÁV EMMA`, `MÁV Vonatinfó`).
2. **`Útvonal` (Route):**
   - Vertical rail-line timeline (`B2` design) with dot indicators (amber ring = active, green = town beer checked, brown = passed, muted = upcoming).
   - Dynamic pub-time pill colored by available minutes (**green** `≥30m`, **amber** `15–29m`, **red** `<15m`).
   - Extra red **`⚠️ Taxi`** badge on Kiskunfélegyháza (`taxiFlag: true`) and **`🍺 IC 715`** / **`🍺 IC 723`** train-beer chips on Szeged and Nagykőrös.
   - Crossed-out original → actual delayed times with per-train delay tags (past delays remain visible as history!).
   - Expandable accordion drawers with pub address, walking distance/time, ticket office hours (`Nyitva · 18:00-ig`, `Nyitva · 18:45-ig`, etc.), notes, and Google Maps search + walking links.
3. **`Taxi/Jegy`:**
   - Complete MÁV ticket-break (*útmegszakítás*) rules & conditions link.
   - Full optional **Felsőtemető taxi** instructions for Kiskunfélegyháza (orientation point, timing breakdown, 14:05 call time from Kistelek, red `pár perc tartalék` warning, 4 clickable `tel:` taxi numbers, disclaimer).
   - Pub-time and minimum-beer formula explanation + `jegy.mav.hu` link.
4. **`Cegléd`:**
   - **Robi Falatozó** (Google Maps + walking directions from Cegléd station).
   - **BORG ApartmanHáz** (`Térkép ↗` location link).
   - **Kárpátia-koncert** (`Gál József Sportcsarnok`): live concert status, map link, walking route from station, walking route from accommodation (`BORG ApartmanHáz → Sportcsarnok`), and ticket info link.

---

## 4. State Machine & Core Logic

All time calculations use **explicit Hungary winter timezone (`+01:00`, CET)** against `TOUR_DATE` (`2026-12-29`) and read `getNow()` (which returns `Date.now() + testOffsetMs` so `?test=1` time travel ticks live every second).

```mermaid
flowchart TD
    A["now < programStart (11:00)"] -->|"before"| B["Pre-trip Countdown<br/>nap · óra · perc · mp"]
    B -->|"11:00 · Szeged resti"| E0["at · at-pub (Szeged)<br/>Most itt iszunk"]
    E0 -->|"85% rule"| F0["at · to-station (sameBuilding)<br/>Úton a vonathoz"]
    F0 -->|"now >= firstDep (11:37 + delay)"| C["transit · Úton<br/>(from [🍺] → to)<br/>Stat: Érkezésig"]
    C -->|"now >= arrMs & netMs <= 0"| F["at · to-station<br/>Stat: Állomásra"]
    C -->|"now >= arrMs & now < arrMs + walkMs"| D["at · to-pub<br/>Stat: Kocsmába"]
    D -->|"now >= arrMs + walkMs"| E["at · at-pub<br/>Most itt iszunk<br/>Stat: Kocsmában még"]
    E -->|"now >= leavePubMs (85% rule)"| F
    F -->|"now >= nextDepMs"| C
    C -->|"now >= lastArr (18:12 + IC 723 delay)"| G["done · Túra befejezve<br/>Completion Hero + 1h grace"]
    G -->|"now >= 2026-12-30 00:00"| H["Farewell / Lock Screen<br/>Stats + see you in 2027"]
```

### 4.1 Timing Formulas (`computeState`)

For any intermediate stop with arrival `arrMs`, next departure `nextDepMs`, and one-way walking time `walkMs = stop.walkMin * 60000`:

- **Total window:** `totalMs = nextDepMs - arrMs`
- **Pub arrival:** `pubArriveMs = arrMs + walkMs`
- **Net pub duration (85% rule):** `pubDurationMs = Math.max(0, (totalMs - 2 * walkMs) * 0.85)`
  - Reserves 15% of the non-walking window as a platform safety buffer.
  - Matches the `Útvonal` timeline pills to the minute:
    - Szatymaz: `50 perc`
    - Kistelek: `26 perc`
    - Kiskunfélegyháza: `46 perc`
    - Kecskemét: `48 perc`
    - Nagykőrös: `48 perc`
- **Leave-pub cutoff:** `leavePubMs = pubArriveMs + pubDurationMs`
- **Sub-phases at a stop (`phase === 'at'`):**
  - `to-pub` (`Kocsmába`): `arrMs ≤ now < pubArriveMs` → counts down to reaching the pub.
  - `at-pub` (`Kocsmában még`, eyebrow `Most itt iszunk`): `pubArriveMs ≤ now < leavePubMs` → counts down to leaving the pub.
  - `to-station` (`Állomásra`, or `Úton a vonathoz` / `Vonathoz` at Szeged where pub and train share the same building): `leavePubMs ≤ now < nextDepMs` (or immediately if `pubDurationMs ≤ 0`) → counts down to train departure.

### 4.2 `Útvonal` Pub-Time Pill Thresholds

| Available Minutes (`rawMin`) | Class | Color |
|---|---|---|
| `≥ 30` | *(default)* | Green |
| `15 – 29` | `.warn` | Amber |
| `1 – 14` | `.danger` | Red |
| `≤ 0` | `.danger` (`0 perc · szoros!`) | Red + connection-risk note |

### 4.3 `Sörméter` Rules & Progressive Unlock

Minimum beers = **7 stops + 1 train beer per started 100 km** (118 km → 2 train beers → **9 minimum**).

| Slot ID | Label | Pub Sub-label | Unlocks When |
|---|---|---|---|
| `szg` | `SZG` | `Resti` | Immediately (start station) |
| `ic1` | `V1` | `715` | `IC 715` departs (`11:37` + delay) |
| `szt` | `SZT` | `Fog.` | `IC 715` arrives Szatymaz (`11:51` + delay) |
| `kst` | `KST` | `Pr.` | `IC 725` arrives Kistelek (`13:04` + delay) |
| `kkf` | `KKF` | `Akv.` | `IC 735` arrives Kiskunfélegyháza (`14:26` + delay) |
| `kec` | `KEC` | `Busz` | `IC 703` arrives Kecskemét (`15:46` + delay) |
| `nkr` | `NKR` | `Göd.` | `IC 713` arrives Nagykőrös (`16:59` + delay) |
| `ic2` | `V2` | `723` | `IC 723` departs (`18:00` + delay) |
| `ceg` | `CEG` | `Robi` | `IC 723` arrives Cegléd (`18:12` + delay) |

- Locked buttons are `disabled` until unlocked (already-checked buttons remain clickable so testers or users can uncheck them).
- `Extra sör` and `Extra tüske` allow `0–99` each and persist separately.
- `Nullázás` was intentionally removed from the production UI to avoid accidental wipes.

### 4.4 Completion Badges & 1-Hour Grace Period (`getDoneBadgeText`)

Evaluated live every second once `phase === 'done'` (and reused on the next-day farewell screen):

| Condition | Badge |
|---|---|
| `base >= 9` AND (`extras.beer > 0` OR `extras.tuske > 0`) | `👑 Legenda resti-mester!` |
| `base >= 9` (no extras) | `🏆 Arany resti-mester!` |
| `base === 8` AND `!checkedBeers.has('ceg')` AND `lastArrMs ≤ now < lastArrMs + 60 min` | `🍺 Megittad az utolsó söröd?` |
| `base >= 6` (after grace expires, or other missing beer) | `😔 Ez most PP volt` |
| `base < 6` | `🤔 Kiszálltál valahol csajozni?` |

### 4.5 Per-Train Delay Tracking (`delayMap`)

- Stored as a map `{ "IC 725": 15 }` rather than a single global offset (`-30` to `+180` minutes, `5`-minute steps).
- Adjusting the delay stepper affects **only `st.activeTrain`** (its departure and arrival only).
- When advancing onto a new leg/station (`st.activeLegIdx > lastActiveLegIdx`, or jumping forward in `?test=1`):
  - **Past legs (`i < activeLegIdx`) keep their recorded delays** as history on the `Útvonal` timeline.
  - **Current & upcoming legs (`i >= activeLegIdx`) reset to `0 p`** via `clearDelaysFromLeg()`.
- `0-ra állít` resets only the current active train (preserving past history).
- Both incoming and outgoing delay chips render on a stop if both trains were delayed.
- `Útvonal` header summary shows `Késés: IC XXX (+N p)` for an active delay, `Aktuális: pontos · N korábbi késés` when only past trains had delays, or `Menetrend szerint`.

### 4.6 Contextual Reminders (`renderContextCard`)

Priority order on the `Élő` tab:

1. **`before`:** Szeged ticket reminder — explicitly warns that day passes and season tickets (*napijegy és bérlet*) are not valid for stop-by-stop interruption.
2. **`done`:** Brief Cegléd evening summary (`Robi Falatozó`, `BORG ApartmanHáz`, `Kárpátia-koncert`).
3. **`transit` on `IC 715` (`activeLegIdx === 0`) & `!ic1`:** Reminder to start the 1st vonatos sör (`V1`).
4. **`at` Nagykőrös (`stopIdx === 5`) & `!ic2`:** Reminder to prepare the 2nd vonatos sör for the delay-adjusted `IC 723` departure.
5. **`transit` on `IC 723` (`activeLegIdx === 5`) & `!ic2`:** Reminder to start the 2nd vonatos sör (`V2`).
6. **`curStop.taxiFlag` (Kiskunfélegyháza):** Red warning card (`pár perc tartalék`) linking to `Taxi/Jegy`.
7. **Kistelek (`stopIdx === 2`):** Reminder to order the taxi at `14:05` when departing Kistelek.

*(Train-beer reminders auto-hide immediately once `V1` / `V2` is checked off.)*

### 4.7 Concert Status Transitions & Next-Day Lock Screen

| Window | Hero 3rd Stat | Label | `Cegléd` Concert Card |
|---|---|---|---|
| `< 18:30` | `<countdown>` | `koncertig` | `Kezdésig: <countdown>` |
| `18:30 – 19:59` | `Már megy a buli!` | `koncertig <countdown>` | `Már megy a buli! · Kezdésig: <countdown>` |
| `20:00 – 23:59` | `KÁRPÁTIA!` | `🎸 élő` | `🎸 KÁRPÁTIA! · Már szól a koncert!` |
| `≥ 2026-12-30 00:00` | Full-screen lock (`#farewell-screen`) | — | Hidden behind farewell stats screen |

The farewell screen (`#farewell-screen`, `z-index: 42`) covers the app and bottom nav, displays final stats (total beers, mandatory `X / 9`, extra tüske, `7 / 7` stops, `118 km`, and any recorded delays), and shows the message: **`Jó kis móka volt!`** / **`Köszönjük, hogy jöttél az idei Szeged–Cegléd resti túrára — találkozunk újra 2027 decemberben! 🍺`**.

### 4.8 External Link Rules

- **Szeged `mapUrl` / `walkUrl`:** `mapUrl` searches `Szeged vasútállomás` (without `+resti`, which fails in Maps). `walkUrl` intentionally **omits `origin=`** so Google Maps routes from the user's current location to Szeged station.
- **MÁVPlusz lookup (`mavUrl`):** Uses `replace(/\s+/g, ' ').trim()` + `encodeURIComponent()` to pre-fill the active train number (`IC 715`, etc.).
- **Kárpátia venue:** Includes separate walking links from **Cegléd station** and from **BORG ApartmanHáz** (`Vécsei utca 24.`).

### 4.9 Performance / DOM Hygiene

- The 1-second `tick()` updates only text nodes (`textContent`) on clocks/countdowns/concert status.
- `renderRouteTimeline()` uses `lastRouteSignature`, `renderContextCard()` uses `lastContextKey`, `renderBeerCounter()` uses `lastBeerUnlockSig`, and header mode switching uses `lastHeroMode` — preventing scroll jumps, accordion collapses, and flicker.

---

## 5. `localStorage` Schema

| Key | Type | Example | Purpose |
|---|---|---|---|
| `resti-beers-v1` | `string[]` | `["szg","ic1","szt"]` | Checked mandatory beer slot IDs (validated against `BEER_SLOTS`). |
| `resti-extras-v1` | `{ beer: number, tuske: number }` | `{"beer":2,"tuske":1}` | Extra beer & tüske counters (`0–99`). |
| `resti-delays-v2` | `Record<string, number>` | `{"IC 715":10,"IC 725":15}` | Per-train delay offsets in minutes (`-30..180`, step `5`). |

---

## 6. PWA & Caching Strategy (`sw.js`)

| Request Type | Strategy | Why |
|---|---|---|
| HTML / navigation (`navigate`, `/`, `*.html`) | **Network-First (`3000ms` `AbortController` timeout, `cache: 'no-store'`)** → cache fallback | Always gets updates online; never hangs on a blank screen in weak signal / tunnels. |
| Same-origin static assets (`manifest.webmanifest`, icons) | **Stale-While-Revalidate** | Instant load with silent background refresh. |
| Cross-origin URLs (Google Maps, MÁVPlusz, EMMA, Vonatinfó, Kárpátia) | **Bypass SW entirely** | Prevents caching third-party or opaque/error responses. |

Additional safeguards:
- `isCacheable(response)` requires `response.ok && response.type === 'basic'`.
- `self.skipWaiting()` on `install` and cache cleanup + `self.clients.claim()` on `activate`.
- `index.html` registers `./sw.js` with **`{ updateViaCache: 'none' }`** so the browser never HTTP-caches `sw.js`.
- `visibilitychange` calls `reg.update()` when returning to the app (e.g., after Google Maps or MÁVPlusz).
- An in-app green **`Frissítés`** banner appears on `updatefound` / `controllerchange` instead of abruptly reloading mid-read.
- Whenever shipping functional edits, **bump both `APP_VERSION` (`index.html`, header/banner text) and `CACHE_VERSION` (`sw.js`) together**.

---

## 7. Manual Testing & `?test=1` Debug Bar

Service workers require `http://localhost` or `https://`:

```bash
cd /Users/tamas/code/restitura2026
python3 -m http.server 8000
```

Open **`http://localhost:8000/?test=1`** (the debug bar is completely hidden on the normal URL and in print, and renders above `#farewell-screen` at `z-index: 45`).

- **9 unique preset chips:** `Valós idő`, `11:42 · Úton 🍺`, `12:58 · Úton`, `13:10 · Kocsmába`, `13:30 · Kistelek`, `13:52 · Állomásra`, `14:40 · KKF taxi`, `17:20 · Nagykőrös`, `18:20 · Kész`, plus **`Dec. 30 · Zárás`**.
- **Timeline slider:** `10:30`–`21:00` (1-minute steps; live clock continues ticking via `testOffsetMs`).
- **Sörök slider:** `0/9`–`9/9` (bidirectionally synced with `Sörméter`; sliding to `0/9` clears extras).
- **Delay helpers:** `Késés +5 p` (applies to active train) and `0 p` (clears entire `delayMap`).
- **`Alapra`** (resets clock, beers, extras, delays, and clears `localStorage` keys) and **`Elrejt`** (collapses to a small floating `Teszt sáv` pill).

For mobile testing on a real phone with full SW support, connect via USB and use Chrome `chrome://inspect` port forwarding (`8000 → localhost:8000`).

---

## 8. Checklist for Reusing in December 2027

1. **Dates & timezone (`index.html`):**
   - Update `<meta name="description">`, `#hero-date`, `#pre-sub`, farewell screen text (`2026. dec. 29.` → `2027`, `2027 decemberben` → `2028 decemberben`).
   - Update `TOUR_DATE`, `NEXT_DAY_MS` (day after tour at `00:00`), and `TZ_OFFSET` (`+01:00` for CET winter).
   - Update `manifest.webmanifest` `description` (and `name`/`short_name` if route changes).
2. **Version & storage keys (prevents 2026 data leaking into 2027!):**
   - Reset `APP_VERSION` (`index.html`) and `CACHE_VERSION` (`sw.js`) — e.g. `resti-tura-2027-v1`.
   - Bump `STORAGE_BEERS`, `STORAGE_EXTRAS`, and `STORAGE_DELAY` (e.g. `-2027-v1`) so last year's beers/delays start clean.
3. **Stops, legs, pubs & ticket offices (`STOPS` & `BEER_SLOTS`):**
   - Replace `STOPS` with new station names, `mono` codes, `arrive`/`depart`, `train` numbers, `pub`, `address`, `walk`/`walkMin`, `trainBeer`, `ticket`/`ticketOk`, `mapUrl`, `walkUrl`, `note`, and optional `taxiFlag`.
   - Update `BEER_SLOTS` (1 slot per stop + 1 train beer per started 100 km) and `getBeerUnlockMs()` if the number/position of train beers changes.
   - Verify every stop's `mapUrl` and `walkUrl` on a phone (omit `origin=` on the starting station's walking link).
4. **Contextual reminders & secondary tabs:**
   - Update `renderContextCard()` indices/copy if the taxi stop or train-beer legs change.
   - Update `Taxi/Jegy` tab instructions, taxi phone numbers, and destination evening tab (`Cegléd` → new endpoint), including `concertMs` / `concertOpenMs` and concert copy.
5. **Pre-trip testing:**
   - Update `?test=1` preset chips in `index.html` to hit each new leg's departure/walk/pub/return/completion timestamps, and run through `Valós idő`, every preset chip, sliders, delays, completion grace period, `Dec. 30 · Zárás`, light/dark theme, and offline reload.
   - On phones that installed the 2026 PWA, remove and re-add to the home screen only if icons or `manifest.webmanifest` `id`/`start_url` change.
