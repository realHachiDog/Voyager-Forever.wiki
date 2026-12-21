# Settings & Slash Commands

## Modular Settings Panel
Open Voyager Settings via **ESC → Settings → AddOns → Voyager: Forever**, **`Ctrl+Click`** on the Minimap/World Map button, the sliders button in the Timetable Card header, or **`/vf settings`**. Every setting has an explanatory hover tooltip.

### 1. Timers & HUD
- **Boat, Zeppelin & Tram Timer Bar** — Floating countdown bar while riding boats, zeppelins, airships, or the Deeprun Tram.
- **Auto-Show Timer Bar at Docks** — Automatically show arrival countdowns while waiting on piers and zeppelin towers.
- **Show Bar When No Timetable Data** *(Default: Off)* — Keep dock bars hidden when no live schedule is available yet.
- **Deeprun Tram Platform Pill** — Shows Track 1 / Track 2 status and warns when the next train arrives on the opposite track.
- **Flight Master Countdown Bar** — Smooth fade-in/out flight duration bar (works independently of the Boat/Tram bar).
- **Flight Map Hover ETA Tooltip** — Displays estimated and learned flight times on Flight Master map nodes.
- **Favorites HUD Bar (Edit Mode)** — Displays starred routes in a click-through floating HUD repositionable through Blizzard HUD Edit Mode.

### 2. Map & Minimap
- **World Map Dock Pins (Native Map)** — Boat/zeppelin pins on Blizzard's native World Map (auto-yields to OpenMap; Leatrix/Mapster compatible).
- **OpenMap Boat & Zeppelin Tooltips** — Live 1-second ticking countdowns injected into OpenMap tooltips.
- **Minimap Pier Badges (1 / 2 / 3)** — Numbered dock markers with hover countdowns on multi-route hubs.
- **Deeprun Tram Minimap Tracks (1 / 2)** — Green/red rail overlays inside the Deeprun Tram.

### 3. Buttons & Windows
- **World Map Timetable Button** — Circular shortcut button in the top-left of the World Map.
- **Minimap Shortcut Button** — Draggable circular button around the Minimap border.
- **Open Timetable on Login** *(Default: Off)* — Automatically open the Local City Timetable upon logging in.

### 4. Addon Integrations *(v1.0.4)*
- **Use Quartz Bars (if installed)** (`useQuartzBars`) — Displays transit countdowns as Quartz Mirror bars, flight durations on Quartz Player cast bar, and a Quartz-styled Deeprun Tram Platform Pill.
- **ElvUI / Tukui Skin** (`skinElvUI`) — Matches backdrops, borders, and bar textures to ElvUI/Tukui at runtime.
- **InFlight Cooperation** (`enableInFlightCompat`) — Read-only `InFlightDB` duration lookup and automatic flight bar yielding.
- **Shift-Click Dock Navigation** (`enableNavClick`) — Sets a dock waypoint via **GuildLedger_Nav** or **Polestar_Nav**.

### 5. Seasonal UI Decorations
- **Seasonal UI Toggle** — Enable or disable the interactive pixel-art seasonal dioramas.
- **Seasonal Theme Dropdown** — Keep on **Automatic (Current Season)** or pin any holiday/seasonal/day-night theme year-round (Winter, New Year's, Spring Day/Night, Summer Day/Night, Autumn Day/Night, Halloween).

### 6. Sound Alerts
- **Departure Sound** — Built-in WoW sound selector (*Boat Docking Warning*, *Alarm Clock 2/3*, *Map Ping*, *Dwarf / Gnome Bell*, or *Off*) with click-to-preview.
- **Flight Landing Sound** — Plays the selected sound when your Flight Master taxi lands (*Off* by default).
- **Alert Lead Time (`0s–60s`)** — Slider controlling how many seconds before departure the alert plays (default `20s`).

### 7. P2P Sync & Compatibility *(Danger Zone)*
- **Voyager P2P Network Sync (`VYF1`)** — Invisible background sharing with other Voyager players.
- **Public Proximity Sync (`YELL`)** — Disable public `YELL` proximity sync while keeping Guild, Party/Raid, and Battle.net sync active.
- **Passive Sync (Polestar & Guild Ledger)** — Silently receive live schedules from Polestar, Guild Ledger, and low-trust DockWatch2.

### Language & Utilities
- **Interface Language:** `Auto (Game Client)` or manually pick from **11 built-in languages** (`enUS`, `huHU`, `deDE`, `frFR`, `esES`/`esMX`, `itIT`, `ptBR`, `ruRU`, `koKR`, `zhCN`, `zhTW`).
- **Reset Window Positions** — Resets Timetable Card, Timer Bar, and Minimap button back to defaults.
- **Run Welcome Wizard** — Re-opens the 3-mode Setup Wizard (`/vf welcome`).

---

## Slash Commands

| Command | Action |
| :--- | :--- |
| `/vf` or `/voyager` | Toggle Local City Timetable |
| `/vf fav` | Open Favorites (`★`) Timetable |
| `/vf all` or `/vf world` | Open Categorized World Timetable |
| `/vf settings` | Open Voyager Settings window |
| `/vf welcome` | Open the First-Run Welcome / Mode Selection Wizard |
| `/vf season <theme>` | Preview or switch the active Seasonal UI theme |
| `/vf status` | Print synced route count, freshness & network telemetry |
| `/vf drift` | Print server-clock drift telemetry between repeated rides |
| `/vf reset` | Reset Timetable Card, Timer Bar & Minimap button positions |
| `/vf clear` | Clear local cached sightings for the current ruleset |
| `/vf testbar` | Preview the Boat Timer Bar for 25 seconds |
