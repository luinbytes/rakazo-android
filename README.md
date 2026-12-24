# Rakazo for Android

[![CI](https://github.com/luinbytes/rakazo-android/actions/workflows/ci.yml/badge.svg)](https://github.com/luinbytes/rakazo-android/actions/workflows/ci.yml)
[![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](https://developer.android.com/about/versions/oreo)
[![Jetpack Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose)
[![Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

Community-maintained native Android client for [Rakazo](https://github.com/elie222/rakazo). Connect it to your self-hosted Rakazo server to chat with agents, follow their work, search, manage settings, and receive notifications from your phone.

> [!NOTE]
> This is a community client. The official Rakazo phone client is the Expo app in the upstream repository.

## Use the app

You need a running Rakazo server and an account on that server. The server URL must use HTTPS unless it points to `localhost` or `127.0.0.1` for development.

Release APKs are not published yet. Until the first release, build the debug APK using the developer instructions below, install it on your device, enter your server URL, and sign in with your Rakazo account.

## Current features

- Agent list, activity, search, settings, and chat threads
- Rich agent messages, approvals, onboarding choices, and Markdown
- Automatic chat refresh while a conversation is open
- Encrypted session storage backed by Android Keystore
- Optional foreground notifications for replies, completed work, failures, and requests for attention

## Current limits

- Notifications require the live connection setting to remain enabled. The server does not provide background push delivery yet.
- Voice, attachments, and remote-computer control are not implemented.
- Rakazo's server API can change while the project is under active development.

## For developers

### Requirements

- JDK 17
- Android SDK 37

### Build and verify

```sh
./gradlew lintDebug testDebugUnitTest assembleDebug
```

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

For local emulator development, forward the server port and connect the app to `http://127.0.0.1:3100`:

```sh
adb reverse tcp:3100 tcp:3100
```

### Project layout

- `app/src/main/java/com/rakazo/app/network` contains the Rakazo API and encrypted session boundary.
- `app/src/main/java/com/rakazo/app/notifications` contains the foreground notification service.
- `app/src/main/java/com/rakazo/app/ui` contains the Jetpack Compose interface.
- `app/src/test` and `app/src/androidTest` contain offline unit and UI tests.

Keep API behavior compatible with [upstream Rakazo](https://github.com/elie222/rakazo), and run the full Gradle check before opening a pull request.

## License

Apache License 2.0. See [LICENSE](LICENSE).

<p align="center">
  <a href="https://luinbytes.dev"><img src=".github/luinbytes-88x31.gif" width="88" height="31" alt="luinbytes.dev"></a>
</p>
