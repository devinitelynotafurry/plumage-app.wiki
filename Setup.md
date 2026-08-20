# Setup

## Requirements

- Android Studio (current stable channel)
- JDK 17
- Android SDK, API level matching `compileSdk` in `app/build.gradle.kts`

## Clone and build

```bash
git clone https://github.com/devinitelynotafurry/plumage-app.git
cd plumage-app
./gradlew assembleDebug
```

## Running checks locally

```bash
./gradlew check        # unit tests + lint + detekt
./gradlew detekt        # static analysis only
./gradlew lint          # Android lint only
```

## No API key needed

Public e926 posts require no authentication. If you add a feature that needs an authenticated e926 request (e.g. favorites), do not commit the key. Use a local, gitignored `local.properties` entry or environment variable, and read it via `BuildConfig` at build time.

## Project layout

Standard single-module Android app layout, feature packages under `app/src/main/java/`, Compose UI colocated with its view model per feature.