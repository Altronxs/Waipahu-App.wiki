# Getting Started

This page walks through setting up **Waipahu-App** for local development.

## Prerequisites

- [Node.js](https://nodejs.org/) (LTS recommended)
- The [Expo Go](https://expo.dev/go) app on your phone, **or** an iOS/Android simulator
- This project uses `expo-dev-client` and native modules like `react-native-maps`, so a [development build](https://docs.expo.dev/develop/development-builds/introduction/) or a production build via EAS is recommended over plain Expo Go. Plain Expo Go alone won't support the native map features.
- **iOS exception**: there's a non-public build of Expo Go (v57.0.9) on TestFlight that does support these native modules, maps included. If you have access to it, you can use that instead of a dev or production build and everything should work on iOS. This isn't the public Expo Go from the App Store, it's a separate TestFlight build, so most people won't have it.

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

This gets wired into the Android build through the `react-native-maps` config plugin in `app.config.js`. You'll need your own key from the [Google Cloud Console](https://console.cloud.google.com/), with the Maps SDK enabled, or the map screen just won't work on Android. This is Android-specific, iOS doesn't need it, since Apple Maps is used there instead.

## Linting

```bash
npm run lint
```

Runs `eslint-config-expo` through ESLint's flat config (`eslint.config.js`).

## Building for Devices

Build configuration lives in `eas.json` for use with [EAS Build](https://docs.expo.dev/build/introduction/). See the [Tech Stack](Tech-Stack) page for more on the build and deploy tooling.

Next: check out [Features](Features) for a tour of what's in the app, or [Project Structure](Project-Structure) to understand how the codebase is laid out.
