# Nexera Medibox

A Flutter control panel for an eight-slot medicine reminder. The app syncs morning, noon and night routines through Cloud Firestore and displays an alert when the device reports an emergency.

[App entry point](lib/main.dart) · [Sign-in](lib/login_page.dart) · [Control panel and sync logic](lib/home_page.dart)

## How a schedule reaches the device

Each routine has its own time, enabled flag and count for each of eight slots. The app and the ESP32 must agree on the slot number. Changing a slot label should leave its physical position unchanged.

| Data | What it controls |
|---|---|
| `slot_names` | Labels for compartments 1 through 8 |
| `morning`, `noon`, `night` | Hour, minute, enabled state and the eight slot counts |
| `patient_message` | Message saved with a schedule |
| `emergency_active` | Alert displayed by the app and cleared when dismissed |

The app merges schedule changes into a single device document. A Firestore listener keeps the control panel up to date.

## Run with a test project

1. Install [Flutter](https://docs.flutter.dev/get-started/install) and follow the [FlutterFire setup guide](https://firebase.google.com/docs/flutter/setup).
2. Create a separate Firebase project for development. Enable email and password authentication, create a test user and restrict Cloud Firestore access to that user.
3. Run `flutter pub get` and `flutterfire configure` in the repository folder. Select your development project and target platform.
4. Confirm the app points to the test project, run `flutter run` and sign in with the test account.

## Check the integration

- Give slots 1 and 8 different test labels. Set different counts for the morning and night routines and sync the changes.
- Check the saved slot numbers in the test project. Reopen the app and confirm that it restores the same settings.
- Set `emergency_active` to true in the test project. Dismiss the alert in the app and check that the flag returns to false.

This repository contains the Flutter app for a team prototype. The ESP32 firmware and hardware are separate. Use fictional data for demonstrations.
