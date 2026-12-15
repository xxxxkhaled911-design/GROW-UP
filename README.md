# GROW UP

Arabic-first Expo / React Native life organizer for Android and iOS.

## Current implementation
- RTL Arabic dashboard with dark/light theme.
- Local persistence using AsyncStorage.
- Create, complete, and delete tasks, calendar items, workouts, meals, and sleep/habit entries.
- Water intake counter and editable height/weight fields.
- Daily local reminders for sleep/wake and date-time reminders for saved entries.
- Cairo prayer-time retrieval using AlAdhan API method 5 (Egyptian General Authority of Survey calculation convention), plus daily local notifications.
- EAS build profiles for Android APK preview and production builds.

## Important prayer-time note
AlAdhan documents method 5 as the Egyptian General Authority of Survey method, but also warns that calculated timings may not always match local government timetables. Before public release, compare sample dates with the currently published official Egyptian Survey Authority timetable and adjust/replace the provider if required. The app intentionally displays a source note and does not invent fallback times.

## Run locally
1. Install Node.js LTS.
2. Run `npm install` in this folder.
3. Run `npx expo start`.
4. Test on a physical device. For full native notification behavior, use an Expo development build rather than relying only on Expo Go.

## Build Android APK
1. Install EAS CLI: `npm install -g eas-cli`.
2. Sign in: `eas login`.
3. Configure the project: `eas build:configure` (if prompted).
4. Build an installable APK: `eas build --platform android --profile preview`.

## Build iOS
Run `eas build --platform ios --profile production`. A valid Apple Developer account and signing configuration are required to distribute/install a production iOS app.

## Current limitations before production
- This workspace has not run a successful npm dependency install or device build; build/runtime validation remains outstanding.
- Prayer API results need comparison against the official published Cairo timetable before being treated as government-verified.
- Height/weight fields currently store the latest values, not a dated measurement history; reports are basic summaries, not yet historical weekly/monthly charts.
- Notification snooze/action buttons and user-defined repeat rules are not yet implemented. OS delivery can be affected by permissions, battery policies, Focus modes, and platform restrictions.
- Native exact-alarm behavior differs across Android versions and iOS; no guarantee of alarm-clock-grade delivery is made.
