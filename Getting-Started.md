# Getting Started

This page walks through setting up **Waipahu-App** for local development.

## Prerequisites

- [Node.js](https://nodejs.org/) (LTS recommended)
- The [Expo Go](https://expo.dev/go) app on your phone, **or** an iOS/Android simulator
- Because this project uses `expo-dev-client` and native modules (notably `react-native-maps`), a [development build](https://docs.expo.dev/develop/development-builds/introduction/) is recommended over plain Expo Go for full functionality — Expo Go alone won't support the native map features.

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Altronxs/Waipahu-App.git
   cd Waipahu-App
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npx expo start
   ```

4. Open the app:
   - Scan the QR code with **Expo Go** (Android) or the **Camera app** (iOS), or
   - Press `i` for the iOS simulator / `a` for the Android emulator in the terminal, or
   - Run natively: `npm run ios` or `npm run android`

## Environment Variables

The Google Maps integration (`react-native-maps`) reads an API key from an environment variable:

```
EXPO_PUBLIC_GOOGLE_MAPS_API_KEY
```

This is wired into the Android build via the `react-native-maps` config plugin in `app.config.js`. You'll need your own key from the [Google Cloud Console](https://console.cloud.google.com/) with the Maps SDK enabled for the map screen to work on Android.

## Linting

```bash
npm run lint
```

Uses `eslint-config-expo` via ESLint's flat config (`eslint.config.js`).

## Resetting to a Blank Project

If you ever want to start from a clean Expo template (for example, to test scaffolding), run:

```bash
npm run reset-project
```

This moves the current app code into an `app-example` directory and creates a blank `app` directory — **use with caution**, as it sets aside the existing WHS app code rather than deleting it.

## Building for Devices

Build configuration lives in `eas.json` for use with [EAS Build](https://docs.expo.dev/build/introduction/). See the [Tech Stack](Tech-Stack) page for more on the build/deploy tooling.

Next: see [Features](Features) for a tour of what's in the app, or [Project Structure](Project-Structure) to understand the codebase layout.
