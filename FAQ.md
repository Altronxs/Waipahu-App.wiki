# FAQ

### The map screen doesn't show anything on Android.

You're probably missing a Google Maps API key. Set the `EXPO_PUBLIC_GOOGLE_MAPS_API_KEY` environment variable, which gets wired into the Android build through the `react-native-maps` config plugin in `app.config.js`. See [Getting Started](Getting-Started#environment-variables).

### Some features don't work in Expo Go.

That's expected. The app uses `expo-dev-client` and native modules like `react-native-maps`, so a [development build](https://docs.expo.dev/develop/development-builds/introduction/) gives you full functionality. Plain Expo Go is more limited. See [Getting Started](Getting-Started#prerequisites).

### What's the difference between `(tabs)`, `(features)`, and `(settings)`?

Screens inside `app/(tabs)/` (Home, Students, Campus Map) show up in the native bottom tab bar. `app/(features)/` holds the content screens, like Bell Schedule, Cafe, and News, that get reached by navigating from within those tab screens, pushed onto the navigation stack. `app/(settings)/` holds settings- and about-type screens (Settings, Author, License) using the same push-from-tabs pattern, just kept separate from the content screens. See [Project Structure](Project-Structure).

### Where does the calendar/events data come from?

Static, bundled data lives in `assets/json/`. There's also a `live-data/` directory (`calendar.json`, `website.json`) meant for data that gets refreshed from live sources rather than baked into the app bundle at build time. The fetching and parsing logic for all of this lives in `src/utils/` (`scheduleServices.js`, `eventServices.js`, `liveServices.js`), not inline in the screens. See [Data Files](Data-Files).

### Who do I contact about the app?

Kyle Baldovi ([@Altronxs](https://github.com/Altronxs)) built the React Native/Expo rebuild. Reach out at kyleboy1010@gmail.com. See [Home](Home) for full credits.
