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
- **New stack screen** (linked from elsewhere, not a tab) → add directly under `app/`
- **Static data** (schedules, club lists, etc.) → `assets/json/`
- **Images/icons** → `assets/images/`
- **Data meant to be refreshed independently of app releases** → `live-data/`

## Reporting Issues

Use the [Issues tab](https://github.com/Altronxs/Waipahu-App/issues) on GitHub to report bugs or suggest features.

## License

This project is maintained for Waipahu High School. License is still TBD, so check the repo's `LICENSE` file for the current terms before reusing any code elsewhere.

## Contact

Questions or feedback? Reach out at kyleboy1010@gmail.com.
