# Why React Native + Expo (and not Swift)

A common question: why isn't a school iOS app just built natively in Swift? Here's the reasoning, which comes down to real constraints rather than a pure technical preference.

## The constraints

1. **No Mac.** Development happens on a Windows laptop. Swift and Xcode require macOS — there's no way to write, build, or run native iOS code without one.

2. **No Apple Developer Program membership.** Apple's Developer Program costs $99/year. When this project started, I was under 18 and paying for that out of pocket wasn't realistic. Without it, there's no way to sign a build for a real device or ship to TestFlight/the App Store.

3. **Expo Go as the only build path.** Because of constraints 1 and 2, the only practical way to get this app running on my own iPhone was through **Expo Go** — Expo's sandbox app that runs a project's JS bundle without needing a paid Apple account or a local Mac build. Expo also offers cloud builds (EAS Build) that compile iOS apps on Expo's own macOS infrastructure, so a local Mac was never strictly required for a production build — but day-to-day development still went through Expo Go.

## The trade-off this creates

Expo Go only supports the native modules bundled into the Expo Go client itself — it can't run arbitrary custom native code, since there's no local (or paid cloud) build step to compile that code in. That rules out any library that needs its own native module unless it's already part of Expo Go's supported set.

The clearest example in this project: **MMKV** (a fast native key-value storage library) isn't usable under Expo Go, because it ships its own native binary. The fix was switching to **`@react-native-async-storage/async-storage`**, which is part of Expo's supported module set and works fine inside Expo Go. It's slower than MMKV and async-only rather than synchronous, but for the app's actual storage needs (settings, small cached data) the difference isn't noticeable.

## Why this is a reasonable trade

- **React Native + Expo** was really the only stack that let a Windows-only, no-budget student ship a working iOS app at all.
- The Expo/NativeWind/Expo Router ecosystem is broad enough that most of what a school app needs (navigation, maps, WebViews, location, fonts) is already supported inside Expo Go, so the module restriction rarely bites.
- If/when a paid Apple Developer account becomes available (e.g. sponsored by the school), the same codebase can move to EAS Build for a full production build with more native module flexibility — no rewrite needed.

## Related Pages

- [Tech Stack](Tech-Stack) — the libraries this decision led to
- [Getting Started](Getting-Started) — running the app via Expo Go / a development build
