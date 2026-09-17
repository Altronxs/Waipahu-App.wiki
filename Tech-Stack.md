# Tech Stack

Here's everything the app is actually built on, broken down by category.

## Core

| Library | Version | Purpose |
|---|---|---|
| [Expo](https://expo.dev/) | SDK 57 | Build, run, and deploy tooling |
| [React Native](https://reactnative.dev/) | 0.86 | App framework |
| [React](https://react.dev/) | 19.2 | UI library |
| TypeScript | ~6.0 | Type safety |

## Navigation

| Library | Purpose |
|---|---|
| [Expo Router](https://docs.expo.dev/router/introduction/) | File-based routing |
| `expo-router/unstable-native-tabs` (NativeTabs) | Native bottom tab bar |
| `@react-navigation/bottom-tabs`, `@react-navigation/native`, `@react-navigation/elements` | Navigation primitives underlying Expo Router |

## Styling

| Library | Purpose |
|---|---|
| [NativeWind](https://www.nativewind.dev/) + Tailwind CSS | Utility-first styling for React Native |
| Expo Google Fonts (Barlow Semi Condensed, Noto Serif, Roboto, Source Serif Pro) | Custom typography |

## Native / Device Features

| Library | Purpose |
|---|---|
| [react-native-maps](https://github.com/react-native-maps/react-native-maps) | Interactive campus map |
| `expo-location` | Location access for the map |
| `react-native-webview` | Embedded web content (e.g. the Staff directory) |
| `expo-glass-effect`, `expo-symbols` | iOS visual effects/icons |
| `expo-image` | Optimized image rendering, including native GIF support (used by `MarauderLoadingBadge`) |
| `@react-native-async-storage/async-storage` | Local persistent storage |
| `react-native-reanimated`, `react-native-worklets`, `react-native-gesture-handler` | Animations and gestures |

## Data / Parsing

| Library | Purpose |
|---|---|
| `@xmldom/xmldom`, `react-native-html-parser` | Parsing XML/HTML content (e.g. for scraping/embedding external data sources) |
| `react-native-element-dropdown` | Dropdown UI components |

## Tooling

| Tool | Purpose |
|---|---|
| ESLint (`eslint-config-expo`, flat config) | Linting |
| [EAS](https://docs.expo.dev/eas/) (`eas.json`) | Build and deployment configuration |
| Metro (`metro.config.js`) | JS bundler config |
| Babel (`babel.config.js`) | Transpilation config |

See `package.json` for exact pinned versions, since these get bumped fairly often.

## Related Pages

- [Why React Native + Expo](Why-React-Native-Expo) — why this stack was chosen over native Swift, and the trade-offs that came with it (e.g. MMKV → AsyncStorage)
- [Getting Started](Getting-Started) — installing and running with this stack
- [Project Structure](Project-Structure) — where these pieces are used
