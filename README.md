# AudiControl

AudiControl is an unofficial Android app for Audi vehicle control and monitoring that lets Audi owners lock, unlock and check their car through the myAudi (Audi connect) API, with a Bluetooth OBD-II / CAN bridge path for live data.

> AudiControl is an independent, unofficial application. It is not affiliated with, endorsed by, or connected to Audi AG, Volkswagen Group, or any of their subsidiaries. Remote features require an active Audi connect PLUS subscription, and the app may stop working if Audi changes their API.

## Features

- **myAudi sign-in** with OAuth 2.0 (AppAuth) and encrypted token storage
- **Dashboard:** lock state, fuel level, range, odometer and doors, with ring gauges and a vehicle silhouette
- **Remote controls:** lock / unlock, honk & flash, and send a navigation destination to the car
- **Live data over OBD-II:** Bluetooth (SPP) connection to an ELM327-style adapter, with Audi CAN message parsing and a live dashboard
- **VIN lookup:** scan a VIN with the camera (CameraX + ML Kit text recognition) or type it in, then decode it and fetch vehicle photos
- **Pluggable vehicle backends:** `MyAudiBackend` today; `CanBridgeBackend` (climate and infotainment control) is stubbed for a future CAN bridge (v2)
- **Mock mode** banner when no live vehicle is connected

## Tech stack

- Kotlin 2.0, Jetpack Compose, Material 3, Navigation Compose, ViewModel
- Retrofit + OkHttp + kotlinx.serialization for the myAudi REST API
- AppAuth (OAuth 2.0), AndroidX Security Crypto, WorkManager
- CameraX + ML Kit text recognition, Coil for images
- Gradle (Kotlin DSL) with a version catalog, AGP 8.5; minSdk 26, targetSdk 34

## Getting started

### Requirements

- Android Studio
- JDK 11+
- Android SDK

### Build

Open the project in Android Studio and sync Gradle, or build from the command line:

```bash
./gradlew build
```

### Build Debug APK

```bash
./gradlew assembleDebug
```

### Run Tests

```bash
./gradlew test
```

## Project structure

The main application code is in the `app/` directory, under `app/src/main/java/com/audicontrol/`:

```
auth/    myAudi OAuth config, token exchange and storage
data/    Retrofit API service, vehicle backends (myAudi, CAN bridge), VIN lookup, vehicle images
obd/     Bluetooth OBD connection, Audi CAN protocol, live data stream
ui/      Compose screens: login, setup, dashboard, live dashboard, actions, VIN lookup/scanner, about
theme/   Material 3 colors, shapes and typography
```

## License

MIT License, see [LICENSE](LICENSE).
