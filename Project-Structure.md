# Project Structure

Waipahu-App uses [Expo Router](https://docs.expo.dev/router/introduction/) for file-based routing, so the folder layout under `app/` directly maps to the app's navigation.

```
Waipahu-App/
├── app/                       # Expo Router screens (file-based routing)
│   ├── (tabs)/                  # Bottom tab screens
│   │   ├── index.tsx              # Home
│   │   ├── student.tsx            # Students
│   │   ├── map.tsx                # Campus Map
│   │   └── _layout.tsx            # NativeTabs navigation config
│   ├── _layout.tsx              # Root layout
│   ├── academy.tsx               # Career academies info
│   ├── athletics.tsx
│   ├── author.tsx
│   ├── bell.tsx                  # Bell schedule
│   ├── cafe.tsx
│   ├── calendar.tsx
│   ├── clubs.tsx
│   ├── contacts.tsx
│   ├── events.tsx                # Upcoming events feed
│   ├── globals.css               # Tailwind/NativeWind global styles
│   ├── legacy.tsx                # Legacy classes/teams social links
│   ├── news.tsx
│   ├── registrar.tsx
│   ├── settings.tsx
│   ├── staff.tsx                 # Embedded staff directory (WebView)
│   └── vision.tsx
├── assets/
│   ├── images/                   # Icons, backgrounds, campus/map assets
│   ├── json/                     # clubData, mapdata, calendar, school_schedule, eventService, schedule
│   └── pdf/                      # Campus map PDF
├── live-data/
│   ├── calendar.json
│   └── website.json
├── app.config.js                # Expo app configuration (JS, for env-var driven config)
├── eas.json                     # EAS build configuration
├── tailwind.config.js
├── babel.config.js
├── metro.config.js
├── eslint.config.js
├── nativewind-env.d.ts
├── tsconfig.json
└── package.json
```

## Key Conventions

- **`app/(tabs)/`** — the parenthesized folder name is an Expo Router *route group*; it groups the three tab screens under a shared `_layout.tsx` without adding `(tabs)` to the URL/route path.
- **`_layout.tsx` files** — define navigation structure (stack, tabs) for their directory. There's one at the app root and one inside `(tabs)`.
- **Top-level screens outside `(tabs)`** (e.g. `bell.tsx`, `cafe.tsx`, `news.tsx`) are pushed onto the navigation stack from within the tabbed screens rather than appearing as their own tabs.
- **`globals.css`** feeds NativeWind/Tailwind, so styling is largely utility-class based (`className="..."`) rather than `StyleSheet.create`.
- **Config as JS, not JSON**: the project uses `app.config.js` instead of a static `app.json`, which allows environment-variable-driven values like the Google Maps API key.

## Related Pages

- [Tech Stack](Tech-Stack) — the libraries this structure depends on
- [Features](Features) — what each screen does
- [Getting Started](Getting-Started) — running this locally
