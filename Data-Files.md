# Data Files (`assets/json/`)

Most of Waipahu-App's content-driven screens (schedule, calendar, clubs, campus map, FAQ) don't have their data hardcoded into the UI. The static data itself lives under `assets/json/`, and the service modules that fetch fresher "live" copies of some of it over the network live separately in `src/utils/`.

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

- `schedule` is an ordered array of 11 schedule types: Monday, Tuesday, Wednesday, Thursday, Friday, A Assembly, Double-B Assembly, C Assembly, No School, Exam A, Exam B.
- Each entry's position in the array lines up with the single-character codes in the `comment` field (`0`-`8`, then `9` and `a` for the 2 exam schedules).
- Each `timeSchedule` entry is a period, passing, or recess block with a `name`, `start`, and `end` (24-hour `HH:MM`).

This file gets consumed by `bell.tsx`, and indirectly by the home screen, to render the bell schedule.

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

- `scheduleID` is a 5-character string, 1 character per weekday (Mon-Fri), where each character is a code from the `comment` legend.
- Example: `"81134"` means Monday = No School (`8`), Tuesday = Tuesday Schedule (`1`), Wednesday = Tuesday Schedule (`1`), which is a substitute schedule day, Thursday = Thursday Schedule (`3`), and Friday = Friday Schedule (`4`).
- `start`/`end` are `M-D-YY` formatted dates marking the week's date range.

Together, `calendar.json` and `school_schedule.json` let the app answer "what does today's bell schedule look like?" without needing any backend. It just looks up the current week, grabs that day's code, then matches it against the right `timeSchedule`.

### Live version

`live-data/calendar.json` is a near-duplicate of `assets/json/calendar.json`, but it's meant to be the source of truth that gets updated independently of app releases. `assets/json/calendar.json` is just the bundled fallback.

`src/utils/scheduleServices.js`'s `fetchSchoolCalendar()` fetches the live copy from:
```
https://raw.githubusercontent.com/Altronxs/Waipahu-App/refs/heads/main/live-data/calendar.json
```
with a 10-second timeout, and falls back to the bundled `assets/json/calendar.json` if the request fails or times out. So the calendar can get updated just by editing and pushing `live-data/calendar.json` to the repo, no app store release needed.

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
- `supervisor` is the advising staff member, usually abbreviated as first initial plus last name.

## `mapdata.json` — Campus Map Overlays

Backs the interactive Campus Map (`app/(tabs)/map.tsx`). This defines the polygon overlays and markers drawn on top of the base map/campus image for `react-native-maps`.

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
      "markerText": "A",
      "fillColor": "#00008050",
      "strokeColor": "#ae8c52"
    },
    {
      "name": "Portables 35-37",
      "polygon": [...],
      "marker": [...],
      "markerText": "P",
      "layoutNeed": true,
      "firstFloor": ["P35", "P36", "P37"],
      "fillColor": "#00008050",
      "strokeColor": "#ae8c52"
    }
  ]
}
```

- The first entry is a special root record (`image`, `layoutNeed: true`) that represents the base campus map itself, not an actual building.
- Every entry after that represents 1 campus building or area:
  - `polygon` — an array of `[latitude, longitude]` pairs outlining the building's footprint, drawn as an overlay shape on the map
  - `marker` — a single `[latitude, longitude]` point for the label/pin
  - `markerText` — short label shown on the map (e.g. `"A"`, `"P"`)
  - `iconNeed` — whether this entry should render a custom icon instead of, or alongside, the polygon
  - `layoutNeed` / `firstFloor` — present on buildings with an internal layout, like ones listing rooms such as `P35`-`P37` that the UI can drill into
  - `fillColor` / `strokeColor` — optional per-building colors for the polygon overlay (see [Custom Polygon Colors](#custom-polygon-colors) below)

### Custom Polygon Colors

Each building's overlay color is set in `mapdata.json` instead of being hardcoded in `map.tsx`. Both fields are optional strings passed straight through to the `react-native-maps` `<Polygon>` component:

| Field | Controls | Format |
|---|---|---|
| `fillColor` | The inside of the building's polygon | Hex color, with an optional alpha pair at the end (`#RRGGBBAA`) |
| `strokeColor` | The polygon's outline (drawn at a stroke width of 1) | Hex color (`#RRGGBB`) |

- The alpha pair is what makes the fill see-through. For example, `#00008050` is dark blue (`#000080`) at roughly 31% opacity (`0x50` out of `0xFF`), so the map underneath still shows through.
- **Default scheme**: most buildings use a dark blue fill (`#00008050`) with a gold outline (`#ae8c52`).
- **Custom colors**: a building can override the default by setting its own values. For example, 2 entries currently use a red scheme, `"fillColor": "#EA433550"` with `"strokeColor": "#EA4335"`, to stand out from the rest.
- **Missing fields**: if an entry leaves either field out, that value is `undefined` and `react-native-maps` falls back to its own default for it. The root "Waipahu High Campus Map" record doesn't set colors because it isn't a real building.
- The `Polygon` rendering lives in `app/(tabs)/map.tsx`, which reads `feature.fillColor` and `feature.strokeColor` for every entry in `mapData`.

To recolor a building, edit its two fields in `assets/json/mapdata.json`, then reload the app. No code change is needed.

## `qaData.json` — In-App FAQ Content

Backs the FAQ screen (`app/(settings)/faq.tsx`). Like the clubs and map data, the questions and answers live in a JSON file instead of inside the screen, so the content can be edited without touching any UI code.

```json
{
  "qaData": [
    {
      "id": 1,
      "category": "Schedule",
      "question": "Where can I see today's bell schedule?",
      "answer": "On the Bell Schedule screen. The app checks the school calendar..."
    },
    {
      "id": 2,
      "question": "How does the app know which schedule to show?",
      "answer": "The school calendar gives every weekday of the year a schedule type..."
    },
    ...
  ]
}
```

- `id` is a number, counting up from `1` in file order.
- `question` and `answer` are plain strings.
- `category` is optional. Entries are ordered by group, and `category` is only set on the first entry of each group (like `id` 1 above), not on every entry.
- There are currently 19 entries across 5 categories: Schedule, Campus Map, "News, Cafe & Campus Life", AI Use, and Help & Feedback.
- Answers that need a list or a paragraph break use escape sequences inside the string: `\n\t- ` starts a bullet line, and `\n\n` starts a new paragraph. The career academies answer (`id` 13) is an example.

A couple of things to keep in mind when editing it:

- **Cross-references use the question text.** The schedule answer (`id` 4) points readers to the question "How do I report a bug or suggest a feature?" for contact info. If that question gets reworded, update the reference too.
- **Contact info is repeated.** The Help & Feedback answers (`id` 18 and 19) hold the contact details for the app maintainer and AOIT, and a few other answers tell readers to report issues on GitHub or contact AOIT. Check those when contacts change.
- **Wording is third-person**, except the AI Use section, which is written in first person.

To add or change a FAQ entry, edit `assets/json/qaData.json`, then reload the app. No code change is needed.

## Service Modules (`src/utils/`, not static data)

These used to sit as loose `.js` files inside `assets/json/`, which never quite made sense since they're fetch/parse logic, not data. They've since moved to their own `src/utils/` folder and been renamed to match:

| File | Key exports | Purpose |
|---|---|---|
| `scheduleServices.js` (was `schedule.js`) | `fetchSchoolCalendar()`, `findCalendarEntryForDate()`, `getTodaySchedule()`, `calculateCurrentPeriod()` | Fetches the live `calendar.json` from GitHub with a 10s timeout (falling back to the bundled copy on failure), then works out which schedule type applies today and which period is currently active |
| `liveServices.js` | `fetchSchoolMenu()`, `getSchoolMenu()` | Fetches `live-data/website.json` from GitHub and returns the cafe menu PDF link (`data.website[0].menu`) |
| `eventServices.js` (was `eventService.js`) | `parseEventsXML()`, `fetchSchoolEvents()`, `getSchoolEvents()`, `loadWebsiteData()` | Parses an RSS/XML feed string into up to 5 structured event objects (`name`, `month`, `day`, `time`), plus the fetch/caching logic around it, for the Events, News, Home, and Settings screens |

`scheduleServices.js` and `eventServices.js` are each imported from multiple screens now (Home, Bell, Settings, Events), which is the main reason they got pulled out of `assets/json/` and into a proper `src/utils/` service layer instead of staying screen-local.

## `assets/pdf/`

Holds a static campus map PDF. It works as a fallback or a printable reference alongside the interactive map.

## Related Pages

- [Features](Features) — which screens consume each of these files
- [Project Structure](Project-Structure) — where this fits in the overall codebase
