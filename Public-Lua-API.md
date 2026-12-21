# Public Lua API (`_G.VoyagerForeverAPI`)

Voyager: Forever exposes a strictly **read-only** public Lua API (`_G.VoyagerForeverAPI`, alias `_G.ForeverTransitAPI`) for WeakAuras, map addons, and companion tools. All returned tables are fresh shallow copies; external callers cannot inject sightings or trigger network broadcasts.

---

## Checking Availability

```lua
local api = _G.VoyagerForeverAPI
if api and api:GetAPIVersion() >= 1 then
    -- Safe to query Voyager: Forever
end
```

---

## Methods

### `api:GetVersion()` -> `string`
Returns the addon version string (e.g. `"1.0.4"`).

### `api:GetAPIVersion()` -> `number`
Returns the API schema version (`1`).

### `api:GetNextArrival(serviceId, side)` -> `arrSec, depSec, isTimed, trustTier, routeId, ageSec`
Returns the next arrival/departure countdown for a service (`side` = `"a"` or `"b"`):
- `arrSec`: `0` if currently boarding/docked, otherwise seconds until arrival (`nil` if untimed)
- `depSec`: seconds until departure (`nil` if untimed)
- `isTimed`: `boolean`
- `trustTier`: `1` (Local), `2` (Guild/BNet), or `3` (Public / DockWatch2)
- `routeId`: internal route ID (e.g. `"path-293"`, `"tram-176080"`)
- `ageSec`: seconds since the sighting was recorded

```lua
local arrSec, depSec, isTimed = _G.VoyagerForeverAPI:GetNextArrival("boat-stormwind-auberdine", "a")
if isTimed then
    if arrSec == 0 then
        print("Boarding! Departs in", depSec, "sec")
    else
        print("Arrives in", arrSec, "sec")
    end
end
```

### `api:GetRouteState(routeId)` -> `table | nil`
Returns a shallow-copied table describing a calibrated route:
`{ routeId, kind, periodMs, epochMs, seenAt, ageSec, trustTier, verified, isDocked, departInSec }`.

### `api:GetLocalDepartures()` -> `table[]`
Returns an array of shallow-copied local city departures near the player (matching `/vf`).

### `api:GetAllServices()` -> `table[]`
Returns metadata for every boat, zeppelin, airship, and tram service (`{ id, kind, faction, from, to, oneWay, circuit, nextLeg }`).

### `api:GetCaption(serviceId, side)` -> `string`
Returns a localized human-readable status string (e.g. `"Boarding! Departs in: 42s"` or `"No timetable data"`).

### `api:GetFavorites()` -> `table[]`
Returns a shallow copy of the user's starred route directions (matching the **★ Favorites** tab and floating Favorites HUD).

### `api:IsFavorite(serviceId, side)` -> `boolean`
Returns `true` if the specified service direction is currently starred in the user's Favorites.

---

## Event Callbacks

Subscribe to allowlisted events (`FT_TIMETABLE_UPDATED`, `FT_CALIBRATED`, `FT_BOARDING_STARTED`, `FT_FAVORITES_UPDATED`):

```lua
local function OnVoyagerEvent(event, arg1, arg2)
    if event == "FT_BOARDING_STARTED" then
        print("Now boarding:", arg1, arg2)
    elseif event == "FT_FAVORITES_UPDATED" then
        print("Favorites changed!")
    end
end

_G.VoyagerForeverAPI:RegisterCallback("FT_BOARDING_STARTED", OnVoyagerEvent)
-- Later:
_G.VoyagerForeverAPI:UnregisterCallback("FT_BOARDING_STARTED", OnVoyagerEvent)
```
