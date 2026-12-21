# ⛵ Welcome to the Voyager: Forever Wiki

**Voyager: Forever** is a lightweight, zero-dependency travel companion for **World of Warcraft: Forever (`Interface 16001`)** that gives you live countdowns for every **Boat, Zeppelin, Airship, Deeprun Tram, and Flight Master** across Azeroth — completely automatically.

<p align="center">
  <img src="https://raw.githubusercontent.com/realHachiDog/Voyager-Forever/main/Docs/Media/WorldTimeTable-Compressed.gif" alt="Voyager World Timetable" width="48%" />
  &nbsp;
  <img src="https://raw.githubusercontent.com/realHachiDog/Voyager-Forever/main/Docs/Media/LocalTimers-Compressed.gif" alt="Voyager Local Dock Timers" width="48%" />
</p>

> **Latest Release: `v1.0.4`** — Now featuring **Quartz (Quartz3) bars & Platform Pill**, **ElvUI / Tukui skinning**, **InFlight cooperation**, **LibDataBroker (`LDB`)**, **`Shift-Click` dock waypoints** (**GuildLedger_Nav** / **Polestar_Nav**), **Leatrix Maps & Mapster** compatibility, **low-trust DockWatch2 passive harvesting**, **Favorites HUD (Edit Mode)**, **Sound Alerts**, and **year-round interactive pixel-art Seasonal Decorations**!

---

## 🚀 Quick Start

1. **Install Voyager: Forever** via [CurseForge](https://www.curseforge.com/wow/addons/voyager-forever) or place the `VoyagerForever` folder inside `Interface/AddOns/`.
2. On your first login, the **Welcome Wizard** (`/vf welcome`) lets you pick your preferred mode in one click:
   - **Boats & Tram Only** — live timetables, dock timers, and map pins (Flight Master timer off).
   - **Full Voyager (All)** *(Recommended)* — everything enabled.
   - **Flight Timer Only** — only the Flight Master countdown bar and Flight Map hover durations.
3. Click the **Minimap button**, the **World Map top-left button**, or type **`/vf`** to open your live City Timetable:
   - **`Right-Click`** or **`/vf all`** — full categorized World Timetable.
   - **`Shift-Click`** or **`/vf fav`** — Favorites (`★`) tab.
   - **`Ctrl-Click`** or **`/vf settings`** — open modular Voyager Settings.

---

## 📚 Wiki Pages

- **[Features & UI Guide](Features-and-UI)** — Local / ★ Favorites / All Timetables, Favorites HUD (Edit Mode), Pier Timers, World Refresh banner, Minimap Pier Badges, Deeprun Tram Tracks, Flight Master ETA & Sound Alerts, and year-round interactive Seasonal UI.
- **[Addon Integrations](Addon-Integrations)** — Zero-bundled-library integrations for **Quartz**, **ElvUI / Tukui**, **InFlight**, **LibDataBroker**, **GuildLedger_Nav / Polestar_Nav**, **OpenMap**, **Leatrix Maps / Mapster**, **Guild Ledger: Forever**, **Polestar**, and **DockWatch2**.
- **[How P2P Sync Works](How-P2P-Sync-Works)** — Invisible `VYF1` gossip, Public Proximity `YELL` toggle, and passive read-only harvesting (`PolestarT1`, `GLF2`, and low-trust `DockWatch2`).
- **[Settings & Slash Commands](Settings-and-Commands)** — Complete reference for every toggle (Timers, Integrations, Seasonal Themes, Sound Alerts, P2P Sync, 11 languages) and `/vf` command.
- **[Public Lua API](Public-Lua-API)** — Read-only `_G.VoyagerForeverAPI` documentation including Favorites helpers and event callbacks.
- **[FAQ & Troubleshooting](FAQ-and-Troubleshooting)** — Common questions, World Refresh banner behavior, seasonal themes, measurement age explanations, and compatibility tips.
