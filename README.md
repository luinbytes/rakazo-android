# Rakazo for Android

Community-maintained native Android client for [Rakazo](https://github.com/elie222/rakazo). The official Rakazo phone client remains the Expo app in the upstream repository.

## Requirements

- JDK 17
- Android SDK 37

## Build

```sh
./gradlew assembleDebug
```

The app connects to a self-hosted Rakazo server, stores its Better Auth session with an Android Keystore key, and renders the authenticated agents, activity, search, settings, and thread surfaces. Endpoint setup requires HTTPS except for loopback. For emulator development, use `adb reverse tcp:3100 tcp:3100` and connect to `http://127.0.0.1:3100`.

Android notifications use an opt-in foreground live connection for working/idle status, messages, scheduled-task completions, failures, and requests for attention. A future server transport is still required for push delivery while that live connection is disabled. Voice, attachments, and remote-computer transport remain subsequent slices; demo data stays confined to Compose previews and tests.
