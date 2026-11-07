# Contributing

This project welcomes contributions from Waipahu High School students, alumni, and staff.

## Workflow

1. Fork the repo
2. Create a feature branch:
   ```bash
   git checkout -b feature/your-feature
   ```
3. Commit your changes:
   ```bash
   git commit -m "Add your feature"
   ```
4. Push to the branch:
   ```bash
   git push origin feature/your-feature
   ```
5. Open a Pull Request

## Before You Submit

- Run the linter and fix anything it flags:
  ```bash
  npm run lint
  ```
- Test your changes on a device or simulator. See [Getting Started](Getting-Started) for setup, but keep in mind native modules like `react-native-maps` need a development build, not plain Expo Go.
- Keep screen files consistent with the existing pattern: 1 screen per file under `app/`, styled with NativeWind/Tailwind utility classes.

## Where to Add Things

- **New tab screen** → add to `app/(tabs)/` and register it in `app/(tabs)/_layout.tsx`
- **New content screen** (schedule/news/clubs-type, pushed from the tabs) → add to `app/(features)/` and register it in `app/(features)/_layout.tsx`
- **New settings or about-type screen** → add to `app/(settings)/` and register it in `app/(settings)/_layout.tsx`
- **Reusable UI component** (used by more than 1 screen) → `components/`. Any screen with a `ScrollView` should end with `FooterPage`, and if a screen needs the school banner, use `HeaderPage`, instead of rebuilding either one
- **Data-fetching, parsing, or schedule/calendar logic** → `src/utils/`
- **Static data** (schedules, club lists, FAQ content, etc.) → `assets/json/`
- **Images/icons** → `assets/images/`
- **Data meant to be refreshed independently of app releases** → `live-data/`

See [Project Structure](Project-Structure) for why the screens are split into 3 route groups instead of 1 flat list.

## Reporting Issues

Use the [Issues tab](https://github.com/Altronxs/Waipahu-App/issues) on GitHub to report bugs or suggest features.

## License

This project is licensed under the Apache License 2.0. Check the repo's `LICENSE` file for the full terms before reusing any code elsewhere.

## Contact

Questions or feedback? Reach out at kyleboy1010@gmail.com.
