# Features & UI Guide

## 1. Local, ★ Favorites & World Timetables (`/vf`, `/vf fav`, `/vf all`)
Switch seamlessly between **Local**, **★ (Favorites)**, and **All** right from the top-right header tabs. The window stays anchored cleanly with a custom sleek scrollbar, hover highlights, and a quick Settings gear/sliders button in the header.

- **Local City Timetable (`/vf`):** Automatically detects every boat, zeppelin, airship, or Deeprun Tram near your current city/zone (with language-independent capital city `uiMapID` matching) and calculates:
  - Live **1-second ticking arrival & departure countdowns**
  - **Walk / Mount ETA** based on your current distance and speed
  - **Catchability Status:** *Boarding! You can make it!*, *Easy to catch*, *Hurry! Tight departure*, *Can't make it*, or *On board!*
- **Favorites Tab (`/vf fav` or `Shift-Click` Minimap/Map button):** Star any route direction account-wide to pin your most-used boats, zeppelins, airships, or trams.
- **Floating Favorites HUD Bar (Edit Mode):** Enable in **Settings → Timers & HUD** to display your starred routes as a sleek, click-through floating HUD with live countdowns and zero-taint **Blizzard HUD Edit Mode** repositioning.
- **World Timetable (`/vf all`):** Categorized overview of every **Alliance Boat**, **Horde Zeppelin**, **Neutral Boat**, **Valanaar Airship**, and **Deeprun Tram** across Azeroth.
- **Measurement Age Tooltips:** Hover any route row to see how old the measurement is (`Fresh` under 45m, `Estimate` 45–120m marked in parentheses like `(52m)`), its source (`Local`, `Guild/BNet`, or `Public`), and why Voyager expires readings after 2 hours to prevent clock drift.

---

## 2. Smart Pier & Dock Timer Bars + World Refresh Banner
- **Automatic Fade-In / Fade-Out:** Step onto a pier, harbor dock, zeppelin tower, or Deeprun Tram platform and a sleek countdown bar smoothly fades in (`0.35s`); step off and it fades away cleanly.
- **Stacked 1–3 Multi-Route Bars:** At busy multi-route hubs (**Auberdine**, **Menethil Harbor**, **Orgrimmar / Undercity / Grom'gol Zeppelin Towers**), Voyager stacks all departing routes neatly so you can see every boat or zeppelin at once.
- **Live Ride Progress:** Once aboard, the bar automatically switches into your live ride progress countdown until arrival. *(Combat lockdown is tracked safely so fighting or dueling on a vessel never falsely drops your ride.)*
- **Prominent World Refresh Banner:** Automatically detects Blizzard's World Refresh (`ShardTransferImminentFrame`) countdown on a closing shard, hides misleading dock countdowns while waiting at any pier, and displays a prominent amber warning banner (*"World refresh in N Minutes — Ships may be delayed until World Refresh finishes"*). Normal timers resume automatically once the refresh ends.
- **Draggable Position:** Drag the bar anywhere on screen; reset anytime via `/vf reset` or Settings.

---

## 3. Minimap Pier Badges (`1 / 2 / 3`) & Deeprun Tram Tracks
- **Numbered Minimap Pier Badges:** On multi-route hubs (Auberdine `1/2/3`, Menethil `1/2`, Orgrimmar `1/2`, Undercity `1/2`, Grom'gol `1/2`), Voyager places clean numbered badges directly on your Minimap. Badges turn **green** while boarding and show a live 1-second ticking countdown on hover.
- **Deeprun Tram Track 1 & Track 2 Overlay:** Inside the Deeprun Tram, Voyager draws green (next train) and red (other track) rail indicators on your Minimap and displays a **Platform Status Pill** beneath the timer bar (or styled as a **Quartz Platform Pill** when Quartz integration is active) warning you if the next train is arriving on the opposite platform.
- **Accurate Track Calibration (`v1.0.4`):** Includes sister-route fallback so missing sightings on one track never lock both tracks to Track 1, and exact **`58.63s`** ride duration (`totalDuration = 59`) so countdowns tick 1:1 in real seconds on both the native bar and Quartz.

---

## 4. Flight Master Timer, Flight Map ETA & Sound Alerts
- **Flight Map Hover Durations:** Hover over any destination at a Flight Master to see estimated multi-hop flight duration (Dijkstra shortest-path) before clicking.
- **Automatic Learning:** After your first flight on a route, Voyager saves the exact measured flight time account-wide (with a `>= 50%` minimum duration guard so disconnected or aborted flights never corrupt saved durations).
- **Smooth In-Flight Countdown Bar:** Counts down your remaining flight time with smooth GPU Fade-In / Fade-Out animations — or yields cleanly to **Quartz** or **InFlight** if enabled.
- **Departure & Flight Landing Sound Alerts:** Two independent built-in WoW sound selectors with click-to-preview:
  - **Departure Sound** (*Boat Docking Warning* default, *Alarm Clock 2/3*, *Map Ping*, *Dwarf / Gnome Bell*, or *Off*) with an **Alert Lead Time** slider (`0s–60s`, default `20s`). Plays strictly on single-route piers (never spams in shared multi-route hubs or right after disembarking).
  - **Flight Landing Sound** (*Off* by default) — alerts you the moment your Flight Master taxi lands.

---

## 5. World Map, OpenMap, Leatrix/Mapster & Navigation
- **Native Blizzard World Map:** Displays enlarged (`30×30`) boat & zeppelin dock pins with dark backing, hover glow, and 1-second ticking hover tooltips, plus a compact circular Timetable button in the top-left corner.
- **OpenMapAPI v5 Integration:** Automatically yields native pins when **OpenMap** is active, injects live 1-second ticking countdowns into OpenMap's Boat, Zeppelin, and Airship tooltips (all 11 languages), and adds a star-able **City Timetable** toggle to OpenMap's Show menu.
- **Leatrix Maps & Mapster Compatibility:** Hooks canvas resize/zoom events with inverse-scale pin compensation and dynamic frame strata/level matching.
- **`Shift-Click` Dock Navigation:** `Shift-Click` any Timetable Card row or World Map dock pin to set a waypoint via **GuildLedger_Nav** or **Polestar_Nav**.

---

## 6. Year-Round Interactive Pixel-Art Seasonal Decorations
Voyager includes a full suite of **100% pure-Lua** (`WHITE8x8`, zero external libraries, zero `.tga`/`.png` assets, zero CPU when idle) interactive day/night seasonal dioramas adorning the **Timetable Card** and **Dock Timer Bar**:

- **Winter (Dec–Jan):** GPU snowfall and adaptive full-width accumulating snowdrift.
- **New Year's (Dec 31 – Jan 2):** 1px ballistic fireworks engine with 10 palettes, glitter trails, and staggered salvos of up to 8 rockets.
- **Spring – Day (Mar–May, 06:00–19:59):** Swaying wildflowers shedding pollen on mouse brush, drifting dandelion fluff, bumblebees, and circling butterflies.
- **Spring – Night (Mar–May, 20:00–05:59):** Moonlit pond with water-lilies, cattails, and swirling fireflies casting water reflections.
- **Summer – Day (Jun–Aug, 06:00–19:59):** Sand dune, swaying palms, drifting clouds, and a mouse-kickable beach ball.
- **Summer – Night (Jun–Aug, 20:00–05:59):** A-frame camping tent (hover to toggle lantern), live fluid-particle campfire stoked by mouse breeze, pine trees, and shooting stars.
- **Autumn – Day & Night (Sep–Nov):** Pumpkins, leaf carpet, and an interactive scurrying hedgehog carrying an apple, pear, or leaf (tumble leaves by day; moonlit splashing rain by night).
- **Halloween (Oct 18 – Nov 2):** Snuffable medieval wax candles (toggling between Warm and Hallowed spectral flames) and hanging bats with autonomous flights & mouse-scare.

Use **Settings → Seasonal UI Decorations → Seasonal Theme** to stay on **Automatic**, disable decorations, or pin any theme year-round (also previewable via `/vf season <theme>`).
