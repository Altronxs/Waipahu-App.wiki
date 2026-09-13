# Why React Native + Expo (and not Swift)

A question I get a lot: why isn't a school iOS app just built natively in Swift? The answer comes down to real constraints, not some technical preference I had going in.

## The constraints

1. **No Mac.** Development happens on a Windows laptop, and Swift and Xcode both require macOS. There's no way to write, build, or run native iOS code without one.

2. **No Apple Developer Program membership.** Apple's Developer Program costs $99 a year. When this project started, I was under 18, and paying for that out of pocket wasn't realistic. Without it, there's no way to sign a build for a real device or ship to TestFlight or the App Store.

3. **Expo Go as the only build path.** Because of constraints 1 and 2, the only practical way to get this app running on my own iPhone was through **Expo Go**, which is Expo's sandbox app that runs a project's JS bundle without needing a paid Apple account or a local Mac build. Expo also offers cloud builds (EAS Build) that compile iOS apps on Expo's own macOS infrastructure, so a local Mac was never strictly required for a production build. Day-to-day development still went through Expo Go, though.

## The trade-off this creates

Expo Go only supports the native modules already bundled into the Expo Go client itself, it can't run arbitrary custom native code since there's no local (or paid cloud) build step to compile that code into anything. That rules out any library that needs its own native module unless it's already part of Expo Go's supported set.

The clearest example in this project is **MMKV**, a fast native key-value storage library. It's not usable under Expo Go because it ships its own native binary. So the fix was switching to **`@react-native-async-storage/async-storage`**, which is part of Expo's supported module set and works fine inside Expo Go. It's slower than MMKV and async-only instead of synchronous, but for what this app actually needs storage for (settings, small cached data) the difference isn't noticeable.

## Why this is a reasonable trade

- **React Native + Expo** was really the only stack that let a Windows-only, no-budget student ship a working iOS app at all.
- The Expo/NativeWind/Expo Router ecosystem is broad enough that most of what a school app needs (navigation, maps, WebViews, location, fonts) is already supported inside Expo Go, so the module restriction rarely comes up.
- If a paid Apple Developer account ever becomes available, say sponsored by the school, the same codebase can move to EAS Build for a full production build with more native module flexibility. No rewrite needed.

## Related Pages

- [Tech Stack](Tech-Stack) — the libraries this decision led to
- [Getting Started](Getting-Started) — running the app via Expo Go / a development build
