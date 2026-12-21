# Addon Integrations

**Voyager: Forever** integrates with popular WoW addons strictly at runtime — **zero external libraries are bundled**, and every optional integration works cleanly whether the companion addon is installed or not.

---

## Display & UI Integrations

### 1. Quartz (`Quartz3`)
- **Toggle:** `Settings → Addon Integrations → Use Quartz Bars (if installed)` (`useQuartzBars`).
- Renders boat, zeppelin, airship, Deeprun Tram, and dock countdowns as **Quartz Mirror** bars (with status colors and a localized **`[Boarding]`** title tag).
- Renders Flight Master countdowns on the **Quartz Player** cast bar (`Flight:BeginFlight`).
- Includes a Quartz-styled **Deeprun Tram Platform Status Pill** (`VoyagerQuartzTramPill`) matching Quartz's statusbar texture, font, scale, alpha, and grow direction.
- Automatically hides Voyager's built-in bar when Quartz renders the timer, while keeping untimed routes and **World Refresh** warnings on the built-in bar.

### 2. ElvUI / Tukui
- **Toggle:** `Settings → Addon Integrations → ElvUI / Tukui Skin` (`skinElvUI`).
- Automatically applies runtime backdrop, border, and statusbar texture styling across Voyager frames to match your ElvUI or Tukui theme.

### 3. InFlight
- **Toggle:** `Settings → Addon Integrations → InFlight Cooperation` (`enableInFlightCompat`).
- Performs read-only duration lookups from `InFlightDB` to enrich Flight Map ETA tooltips.
- Automatically yields Voyager's flight countdown bar when **InFlight** is actively displaying a bar (no duplicate flight bars), while keeping exact flight-time learning and **Flight Landing Sound** alerts active.

### 4. LibDataBroker (`LDB`)
- Automatically registers a **Voyager: Forever** LDB data source when `LibDataBroker-1.1` is present in your UI (e.g., via **Titan Panel**, **ChocolateBar**, **Bazooka**, or **ElvUI DataTexts**).
- Displays live next-departure or active-ride text and shows a live timetable tooltip on hover.

---

## Map & Navigation Integrations

### 5. Dock Navigation Bridge (`GuildLedger_Nav` & `Polestar_Nav`)
- **Toggle:** `Settings → Addon Integrations → Shift-Click Dock Navigation` (`enableNavClick`).
- **`Shift-Click`** any route row in the Timetable Card or any World Map dock pin to set a waypoint to the dock using:
  1. **GuildLedger_Nav** (`_G.GuildLedgerAPI:SetWaypoint`)
  2. **Polestar_Nav** (native Blizzard User Waypoint fallback)

### 6. OpenMap (`OpenMapAPI v5`)
- **Toggle:** `Settings → Map & Minimap → OpenMap Boat & Zeppelin Tooltips`.
- Automatically yields native Blizzard World Map dock pins when **OpenMap** is loaded.
- Injects live 1-second ticking timetables into OpenMap's Boat, Zeppelin, and Airship tooltips (all 11 languages) and adds a star-able **City Timetable** toggle to OpenMap's Show menu.

### 7. Leatrix Maps & Mapster
- Automatically hooks World Map canvas resize/zoom events, applies inverse-scale pin compensation, matches dynamic frame strata/level, and supports `Shift-Click` navigation seamlessly.

---

## Sync & Coexistence Integrations

### 8. Guild Ledger: Forever (`GLF2`)
- **Mutual UI Yielding:** Guild Ledger automatically yields its Travel/Flight HUD bar, Minimap Pier Badges, and Deeprun Tram Minimap Tracks to Voyager when both addons run together.
- **Passive Sync:** Voyager passively reads live `GLF2` (`TRANSIT_SIGHT`) guild broadcasts without sending any packets to Guild Ledger's channel.

### 9. Polestar (`PolestarT1`)
- Voyager passively harvests live `PolestarT1` guild/party/raid schedules read-only (zero packets sent to Polestar's channel).

### 10. DockWatch2 *(Low-Trust Tier 3)*
- Silently harvests same-realm `DockWatch2` departure reports at strict **Tier 3** trust.
- Never relayed into Voyager's `VYF1` mesh: 1 report is treated as tentative on empty routes, and `2+` independent witnesses cross-corroborate within a `±5s` phase tolerance.
