# Features

Waipahu-App is organized as a set of screens reachable from a native bottom tab bar plus additional linked pages. Below is what each one covers.

## Bottom Tabs (`app/(tabs)/`)

| Tab | File | Description |
|---|---|---|
| 🏠 Home | `index.tsx` | Landing screen with quick access to key info |
| 🎓 Students | `student.tsx` | Student-facing resources and info hub |
| 🗺️ Campus Map | `map.tsx` | Interactive map of the WHS campus, built with `react-native-maps` |

Tab navigation itself is configured in `app/(tabs)/_layout.tsx` using Expo Router's `NativeTabs` (`expo-router/unstable-native-tabs`) for a native bottom tab bar look and feel.

## Other Screens (`app/`)

| Screen | File | Description |
|---|---|---|
| 🔔 Bell Schedule | `bell.tsx` | Daily class period times |
| 🍽️ Cafe | `cafe.tsx` | Cafeteria menu |
| 📅 Calendar | `calendar.tsx` | School events and important dates |
| 🎉 Events | `events.tsx` | Upcoming school events feed |
| 📰 News | `news.tsx` | School announcements and news |
| 🏈 Athletics | `athletics.tsx` | Sports info |
| 🎭 Clubs | `clubs.tsx` | Clubs & organizations directory |
| 🏫 Academy | `academy.tsx` | WHS's career academies: Arts & Communication, Health & Sciences, Industrial & Engineering Technology, Natural Resources, and Professional Public Services |
| 📋 Registrar | `registrar.tsx` | Registrar info/resources |
| 👩‍🏫 Staff | `staff.tsx` | Embedded staff directory (via `react-native-webview`) |
| ☎️ Contacts | `contacts.tsx` | School contact directory |
| 🎯 Vision | `vision.tsx` | School vision/mission info |
| 🏛️ Legacy | `legacy.tsx` | Social media links for classes, sports teams, and student groups |
| 👤 Author | `author.tsx` | Credits/about page |
| ⚙️ Settings | `settings.tsx` | App settings |

## Data Sources

Several screens are backed by static or semi-live data rather than hardcoded UI:

- **`assets/json/`** — bundled data such as club listings, campus map data, calendar entries, school schedule, and event data
- **`assets/pdf/`** — a campus map PDF
- **`live-data/calendar.json` and `live-data/website.json`** — data intended to be refreshed from live sources (school calendar and website feeds)

See [Data Files](Data-Files) for the exact structure of each of these.

## Location & Native Features

- **Campus Map** uses `expo-location` (for the user's position) and `react-native-maps` (for the interactive map itself), configured with location permission strings in `app.config.js`.
- **Splash screen, fonts, and icons** are configured via Expo config plugins (`expo-splash-screen`, `expo-font`, Expo Google Fonts packages).

See [Project Structure](Project-Structure) for how these pieces fit together in the codebase, or [Tech Stack](Tech-Stack) for the full list of libraries in use.
