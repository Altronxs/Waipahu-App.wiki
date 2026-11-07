# Features

Waipahu-App is organized as a set of screens reachable from a native bottom tab bar, plus a handful of additional linked pages. Here's what each one covers.

## Bottom Tabs (`app/(tabs)/`)

| Tab | File | Description |
|---|---|---|
| 🏠 Home | `index.tsx` | Landing screen with quick access to key info |
| 🎓 Students | `student.tsx` | Student-facing resources and info hub |
| 🗺️ Campus Map | `map.tsx` | Interactive map of the WHS campus, built with `react-native-maps` |

Tab navigation itself is configured in `app/(tabs)/_layout.tsx` using Expo Router's `NativeTabs` (`expo-router/unstable-native-tabs`), which gives it a native bottom tab bar look instead of a JS-rendered one.

## Feature Screens (`app/(features)/`)

These used to sit flat under `app/`, but they've since moved into their own route group. They're not tabs, they get pushed onto the stack from within the tabbed screens instead.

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

Each screen gets its own header title, set in `app/(features)/_layout.tsx` rather than on the screen itself, so titles stay consistent without repeating that config 13 times.

## Settings Screens (`app/(settings)/`)

| Screen | File | Description |
|---|---|---|
| 👤 Author | `author.tsx` | Credits/about page |
| ❓ FAQ | `faq.tsx` | In-app answers to common questions, grouped into Schedule, Campus Map, News/Cafe/Campus Life, AI Use, and Help & Feedback. Content comes from `assets/json/qaData.json` |
| ⚙️ Settings | `settings.tsx` | Manual schedule override (pick a specific day type instead of relying on auto-detection) and other app preferences, persisted with `@react-native-async-storage/async-storage` |
| 📄 License | `license.tsx` | In-app viewer for the project's license |

Like `(features)`, this is its own route group with its own `_layout.tsx` and slide-in transition, separate from the feature screens.

## Data Sources

A lot of these screens aren't hardcoded UI, they're backed by static or semi-live data instead:

- **`assets/json/`** — bundled data like club listings, campus map data, calendar entries, school schedule, and FAQ content
- **`assets/pdf/`** — a campus map PDF
- **`live-data/calendar.json` and `live-data/website.json`** — data meant to be refreshed from live sources, namely the school calendar and website feeds
- **`src/utils/`** — the service modules (`eventServices.js`, `liveServices.js`, `scheduleServices.js`) that fetch and parse the data above

See [Data Files](Data-Files) for the exact structure of each of these.

## Shared Components (`components/`)

A few small reusable pieces sit outside `app/` entirely:

- **`FocusGate.tsx`** — delays unmounting its children until a screen actually loses focus, so quick tab switches don't tear down and rebuild things unnecessarily
- **`HeaderPage.tsx`** — the top part of the Home screen: the school seal and the "My Voice, My Choice, My Future" slogan on the dark blue banner
- **`FooterPage.tsx`** — the bottom part of the page: the school name, address and phone/fax, the accreditation line, the school and Department of Education seals, and the "Powered by Students & Alumni" credit. It goes at the bottom of every screen that uses a `ScrollView`, so the school info shows up once the content ends (the Home and FAQ screens are two examples)
- **`MarauderLoadingBadge.tsx`** — the shared loading indicator (animated GIF + "LOADING..." text) used across the data-driven screens

## Location & Native Features

- **Campus Map** uses `expo-location` for the user's position and `react-native-maps` for the interactive map itself, both configured with location permission strings in `app.config.js`.
- **Splash screen, fonts, and icons** are handled through Expo config plugins (`expo-splash-screen`, `expo-font`, Expo Google Fonts packages).

See [Project Structure](Project-Structure) for how these pieces fit together in the codebase, or [Tech Stack](Tech-Stack) for the full list of libraries in use.
