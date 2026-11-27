# Tithi Calendar Flutter

A Flutter-based Tithi Calendar starter application.

## Features

- 📅 Monthly calendar
- 📆 Previous and next month navigation
- 📍 Today button
- 📌 Date selection
- 🌐 English / Hindi interface
- 🤖 GitHub Actions workflow for automatic Android APK builds

## Project Structure

```
lib/
  main.dart

.github/
  workflows/
    android-apk.yml

pubspec.yaml
README.md
.gitignore
```

## Getting Started

### Install dependencies

```bash
flutter pub get
```

### Run the app

```bash
flutter run
```

### Build a release APK

```bash
flutter build apk --release
```

The generated APK will be available at:

```
build/app/outputs/flutter-apk/app-release.apk
```

## GitHub Actions

The repository includes a workflow located at:

```
.github/workflows/android-apk.yml
```

Every push to the `main` or `master` branch, or a manual workflow run, builds a release APK and uploads it as a GitHub Actions artifact.

## Current Features

- Calendar view
- Month navigation
- Today shortcut
- Date selection
- Material Design 3 UI
- Android APK build workflow

## Planned Features

- Hindu Tithi calculation
- Nakshatra
- Yoga
- Karana
- Sunrise & Sunset
- Panchang
- Festival list
- Ekadashi reminders
- Amavasya & Purnima
- Notifications
- Dark Mode
- Offline Panchang database

## Requirements

- Flutter 3.x or newer
- Dart 3.x
- Android SDK

## License

This project is provided for educational and personal use. Verify Panchang calculations with reliable astronomical or Panchang data before using the app for religious or time-sensitive purposes.
