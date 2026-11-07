# Project Structure

Waipahu-App uses [Expo Router](https://docs.expo.dev/router/introduction/) for file-based routing, so the folder layout under `app/` maps directly to the app's navigation. No separate router config to keep in sync, the file tree is the router.

```
Waipahu-App/
├── app/                        # Expo Router screens (file-based routing)
│   ├── (tabs)/                   # Bottom tab screens
│   │   ├── index.tsx               # Home
│   │   ├── student.tsx             # Students
│   │   ├── map.tsx                 # Campus Map
│   │   └── _layout.tsx             # NativeTabs navigation config
│   ├── (features)/                # Screens pushed from the tabs, not tabs themselves
│   │   ├── academy.tsx              # Career academies info
│   │   ├── athletics.tsx
│   │   ├── bell.tsx                 # Bell schedule
│   │   ├── cafe.tsx
│   │   ├── calendar.tsx
│   │   ├── clubs.tsx
│   │   ├── contacts.tsx
│   │   ├── events.tsx               # Upcoming events feed
│   │   ├── legacy.tsx               # Legacy classes/teams social links
│   │   ├── news.tsx
│   │   ├── registrar.tsx
│   │   ├── staff.tsx                # Embedded staff directory (WebView)
│   │   ├── vision.tsx
│   │   └── _layout.tsx              # Per-screen titles, shared stack transition
│   ├── (settings)/                # Settings-adjacent screens
│   │   ├── author.tsx               # Credits/about page
│   │   ├── faq.tsx                  # In-app FAQ (reads qaData.json)
│   │   ├── settings.tsx             # Schedule override, app preferences
│   │   ├── license.tsx              # In-app license viewer
│   │   └── _layout.tsx
│   ├── _layout.tsx               # Root layout, stacks (tabs)/(features)/(settings)
│   └── globals.css               # Tailwind/NativeWind global styles
├── components/                  # Shared UI components used across screens
│   ├── FocusGate.tsx
│   ├── FooterPage.tsx            # Bottom school info section
│   ├── HeaderPage.tsx            # Top banner (seal and slogan)
│   └── MarauderLoadingBadge.tsx
├── src/
│   └── utils/                    # Data-fetching/parsing services (not UI, not static data)
│       ├── eventServices.js
│       ├── liveServices.js
│       └── scheduleServices.js
├── assets/
│   ├── images/                   # Icons, backgrounds, campus/map assets
│   ├── json/                     # clubData, mapdata, calendar, school_schedule, qaData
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

- **`app/(tabs)/`, `app/(features)/`, `app/(settings)/`** — 3 parenthesized folders, each an Expo Router *route group*. A route group shares a `_layout.tsx` without adding its own name to the actual URL/route path, so `(features)` and `(settings)` organize the codebase without changing any routes. `app/_layout.tsx` stacks all 3 groups together at the root, with `(features)` and `(settings)` sliding in from the right over the base tabs.
- **`_layout.tsx` files** — define navigation structure (stack, tabs, per-screen titles) for their directory. There's 1 at the app root and 1 inside each of the 3 route groups.
- **Why 3 groups instead of 1 flat list**: screens used to sit directly under `app/`, which worked fine when there were a handful of them, but got messy once schedule, settings, and credits-type screens all mixed in with the actual content screens. `(features)` is content the student is there for (schedule, news, clubs, and so on); `(settings)` is app-level config and about pages. Same navigation pattern (stack, pushed from the tabs), just organized by what the screen is for.
- **`components/`** — shared UI pieces that more than 1 screen uses, so they don't live duplicated inside individual screen files. Small and focused, e.g. `FocusGate` (delays unmount on blur), `MarauderLoadingBadge` (shared loading state UI), and `HeaderPage` / `FooterPage` (the top banner and the bottom school info section, with `FooterPage` ending every screen that scrolls).
- **`src/utils/`** — the service layer. Anything that fetches over the network, parses XML/JSON, or does schedule/calendar math lives here instead of inline in a screen component, so multiple screens (Home, Bell, Settings) can call the same functions instead of duplicating the logic.
- **`globals.css`** feeds NativeWind/Tailwind, so most of the styling is utility-class based (`className="..."`) rather than `StyleSheet.create`.
- **Config as JS, not JSON**: the project uses `app.config.js` instead of a static `app.json`. This is what lets values like the Google Maps API key come from an environment variable instead of being hardcoded.

## Related Pages

- [Tech Stack](Tech-Stack) — the libraries this structure depends on
- [Features](Features) — what each screen does
- [Getting Started](Getting-Started) — running this locally
