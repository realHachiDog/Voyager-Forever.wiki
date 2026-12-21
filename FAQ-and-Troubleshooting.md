# FAQ & Troubleshooting

### Why do some routes say "No timetable data"?
World of Warcraft does not expose boat or zeppelin timers through any client API — schedules must be observed by a player riding the route. Voyager only keeps measurements for **2 hours** to prevent server-clock drift. As soon as you ride a route once, or receive a live sighting from a guildmate, party member, Battle.net friend, or nearby player (including Polestar / Guild Ledger / DockWatch2 users), the live countdown appears immediately.

### What does the number in parentheses like `(52m)` mean?
That shows the **age of the last measurement** in minutes.
- **Under 45 minutes:** Marked as **Fresh** (highest accuracy, no warning tag).
- **45 to 120 minutes:** Marked in amber parentheses (e.g. `(52m)`) as a friendly reminder that minor server-clock drift can build up over time.
- **Over 120 minutes (2 hours):** Automatically expired so you never rely on outdated timers.

### Why did a yellow "World Refresh" banner replace my dock timers?
When Blizzard triggers a shard **World Refresh** (`ShardTransferImminentFrame`), boat and zeppelin schedules pause or desync until the refresh finishes. Voyager detects this automatically, hides potentially misleading dock countdowns, and displays the live World Refresh countdown banner — then restores normal timers immediately afterward.

### Does Voyager work with Quartz, ElvUI, InFlight, OpenMap, Leatrix Maps, and other addons?
**Yes — all integrations are strictly runtime-detected with zero bundled libraries:**
- **Quartz (`Quartz3`):** Shows transit countdowns as Quartz Mirror bars (with `[Boarding]` tag), Flight Master timers on the Quartz Player cast bar, and a Quartz-styled Deeprun Tram Platform Pill.
- **ElvUI / Tukui:** Optional runtime skinning to match your UI theme.
- **InFlight:** Read-only `InFlightDB` flight duration lookup and automatic flight bar yielding while keeping landing-time learning and landing sound alerts.
- **LibDataBroker (`LDB`):** Live text and timetable hover tooltip for Titan Panel, ChocolateBar, Bazooka, and ElvUI DataTexts.
- **GuildLedger_Nav / Polestar_Nav:** `Shift-Click` any Timetable Card row or World Map pin to set a dock waypoint.
- **OpenMap:** Automatically yields native World Map pins and injects live 1-second ticking timers straight into OpenMap tooltips.
- **Leatrix Maps / Mapster:** Canvas resize/zoom hooks with inverse-scale pin compensation and dynamic strata matching.
- **Guild Ledger: Forever:** Automatically yields its Travel/Flight HUD bar, Minimap Pier Badges, and Deeprun Tram Minimap Tracks to Voyager.
- **Polestar & DockWatch2:** Passively reads live `PolestarT1` broadcasts (and low-trust **Tier 3** `DockWatch2` reports, never relayed) without sending a single byte to their channels.

*(See [Addon Integrations](Addon-Integrations) for full details and toggles.)*

### Can I switch seasonal themes anytime or turn them off?
Yes! Go to **Settings → Seasonal UI Decorations** to leave themes on **Automatic**, disable them completely, or pin any seasonal/holiday/day-night theme year-round (also previewable via `/vf season <theme>`).

### Does Voyager cause lag, FPS drops, or chat spam?
**No.**
- Closed windows perform **zero** background drawing.
- All Fade-In/Fade-Out animations run natively on WoW's C++ GPU `AnimationGroup` engine, and all seasonal pixel-art scenes use pure Lua `WHITE8x8` textures with zero CPU cost when idle.
- All P2P packets are tiny (`≤ 240 bytes`), silent (hidden addon channels only), and strictly rate-limited with combat lockdown silence.

### How do I change the addon language?
Open **Settings → AddOns → Voyager: Forever** (or `/vf settings`), pick any of the **11 languages** from the **Interface Language** dropdown, and click **Reload UI**.

### Can I disable a single feature I don't need?
Yes! Every bar, tooltip, pin, Minimap badge, integration, sound alert, seasonal effect, and sync option has its own independent toggle in **Settings → AddOns → Voyager: Forever**.
