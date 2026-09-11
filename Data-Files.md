# Data Files (`assets/json/`)

Waipahu-App keeps most of its content-driven screens (schedule, calendar, clubs, campus map) out of the UI code and in data files under `assets/json/`, plus two service modules that fetch fresher "live" copies of some of this data over the network at runtime.

## `school_schedule.json` — Bell Schedule Definitions

Defines the period times for every schedule *type* the school uses.

```json
{
  "comment": "0 = monday | 1 = tuesday... | 5 = a_asem | 6 = bb_asem | 7 = c_asem | 8 = no school | 9 = EXAM A | a = EXAM B",
  "schedule": [
    { "day": "Monday Schedule", "timeSchedule": [
        { "name": "Period 1", "start": "08:00", "end": "08:47" },
        { "name": "Passing",  "start": "08:47", "end": "08:52" },
        ...
    ]},
    ...
  ]
}
```

- `schedule` is an **ordered array** of 11 schedule types: Monday, Tuesday, Wednesday, Thursday, Friday, A Assembly, Double-B Assembly, C Assembly, No School, Exam A, Exam B.
- Each entry's position in the array corresponds to the single-character codes in the `comment` field (`0`–`8`, then `9` and `a` for the two exam schedules).
- Each `timeSchedule` entry is a period/passing/recess block with a `name`, `start`, and `end` (24-hour `HH:MM`).

This file is consumed by `bell.tsx` (and indirectly by the home screen) to render the bell schedule.

## `calendar.json` — Weekly Schedule Assignments

Maps each week of the school year to which schedule type applies on each day of that week.

```json
{
  "comment": "0 = monday | 1 = tuesday... | 5 = a_asem | 6 = bb_asem | 7 = c_asem | 8 = no school",
  "calendar": [
    { "week": 1, "start": "7-27-26", "end": "7-31-26", "scheduleID": "01234" },
    { "week": 2, "start": "8-3-26",  "end": "8-7-26",  "scheduleID": "81134" },
    ...
  ]
}
```

- `scheduleID` is a **5-character string**, one character per weekday (Mon–Fri), where each character is a code from the `comment` legend.
- Example: `"81134"` means Monday = No School (`8`), Tuesday = Tuesday Schedule (`1`), Wednesday = Tuesday Schedule (`1`) *(a substitute schedule day)*, Thursday = Thursday Schedule (`3`), Friday = Friday Schedule (`4`).
- `start`/`end` are `M-D-YY` formatted dates marking the week's date range.

Together, `calendar.json` + `school_schedule.json` let the app answer "what does today's bell schedule look like?" without any backend — look up the current week, get that day's code, then look up the matching `timeSchedule`.

### Live version

`live-data/calendar.json` is a near-duplicate of `assets/json/calendar.json`, intended to be the **source of truth that gets updated independently of app releases**. `assets/json/calendar.json` is the bundled fallback.

`schedule.js`'s `fetchSchoolCalendar()` fetches the live copy from:
```
https://raw.githubusercontent.com/Altronxs/Waipahu-App/refs/heads/main/live-data/calendar.json
```
with a 10-second timeout, falling back to the bundled `assets/json/calendar.json` if the network request fails or times out. This means the calendar can be updated by editing and pushing `live-data/calendar.json` to the repo — **no app store release required**.

## `clubData.json` — Clubs & Organizations Directory

A flat list backing the Clubs screen (`clubs.tsx`):

```json
{
  "clubData": [
    {
      "name": "Art Club",
      "location": "",
      "supervisor": "N. Sasumana",
      "description": "..."
    },
    ...
  ]
}
```

- `location` is often an empty string when a club doesn't meet in a fixed room.
- `supervisor` is the advising staff member, often abbreviated as first initial + last name.

## `mapdata.json` — Campus Map Overlays

Backs the interactive Campus Map (`app/(tabs)/map.tsx`), defining polygon overlays and markers drawn on top of the base map/campus image for `react-native-maps`.

```json
{
  "mapData": [
    {
      "name": "Waipahu High Campus Map",
      "polygon": [[0, 0]],
      "marker": [0, 0],
      "iconNeed": false,
      "image": "campusMap",
      "layoutNeed": true
    },
    {
      "name": "A1",
      "polygon": [[21.386..., -157.994...], ...],
      "marker": [21.386..., -157.994...],
      "iconNeed": false,
      "markerText": "A"
    },
    {
      "name": "Portables 35-37",
      "polygon": [...],
      "marker": [...],
      "markerText": "P",
      "layoutNeed": true,
      "firstFloor": ["P35", "P36", "P37"]
    }
  ]
}
```

- The **first entry** is a special root record (`image`, `layoutNeed: true`) representing the base campus map itself rather than a building.
- Each subsequent entry represents one campus building/area:
  - `polygon` — an array of `[latitude, longitude]` pairs outlining the building's footprint (drawn as an overlay shape on the map)
  - `marker` — a single `[latitude, longitude]` point for the label/pin
  - `markerText` — short label shown on the map (e.g. `"A"`, `"P"`)
  - `iconNeed` — whether this entry should render a custom icon instead of/alongside the polygon
  - `layoutNeed` / `firstFloor` — present on buildings with an internal layout (e.g. listing rooms like `P35`–`P37`) the UI can drill into

## Service Modules (not static data)

These `.js` files in `assets/json/` aren't data — they're small fetch/parse utilities:

| File | Purpose |
|---|---|
| `schedule.js` | `fetchSchoolCalendar()` — fetches live `calendar.json` from GitHub with a 10s timeout, falls back to the bundled copy on failure |
| `liveServices.js` | `fetchSchoolMenu()` — fetches `live-data/website.json` from GitHub and returns the cafe menu PDF link (`data.website[0].menu`) |
| `eventService.js` | `parseEventsXML()` — parses an RSS/XML feed string into up to 5 structured event objects (`name`, `month`, `day`, `time`) for the Events/News screens |

## `assets/pdf/`

Holds a static campus map PDF, used as a fallback or printable reference alongside the interactive map.

## Related Pages

- [Features](Features) — which screens consume each of these files
- [Project Structure](Project-Structure) — where this fits in the overall codebase
