# FAQ

### The map screen doesn't show anything on Android.

You likely need a Google Maps API key. Set the `EXPO_PUBLIC_GOOGLE_MAPS_API_KEY` environment variable — this is wired into the Android build through the `react-native-maps` config plugin in `app.config.js`. See [Getting Started](Getting-Started#environment-variables).

### Some features don't work in Expo Go.

That's expected. Because the app uses `expo-dev-client` and native modules like `react-native-maps`, a [development build](https://docs.expo.dev/develop/development-builds/introduction/) gives full functionality — plain Expo Go is more limited. See [Getting Started](Getting-Started#prerequisites).

### What's the difference between the `(tabs)` screens and the other screens under `app/`?

Screens inside `app/(tabs)/` (Home, Students, Campus Map) appear in the native bottom tab bar. Everything else under `app/` (Bell Schedule, Cafe, News, etc.) is reached by navigating from within those tab screens, pushed onto the navigation stack. See [Project Structure](Project-Structure).

### I ran `npm run reset-project` by accident — did I lose my work?

No. That script moves the existing `app/` code into an `app-example/` directory and creates a fresh blank `app/` folder; it doesn't delete anything. You can move the code back out of `app-example/` to restore it.

### Where does the calendar/events data come from?

Static/bundled data lives in `assets/json/`. There's also a `live-data/` directory (`calendar.json`, `website.json`) intended for data that's refreshed from live sources rather than baked into the app bundle at build time.

### Who do I contact about the app?

Kyle Baldovi ([@Altronxs](https://github.com/Altronxs)) built the React Native/Expo rebuild — reach out at kyleboy1010@gmail.com. See [Home](Home) for credits.
