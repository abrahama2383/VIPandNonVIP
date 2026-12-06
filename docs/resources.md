## Dynatrace documentation

- [Instrument Android apps with the Dynatrace Android Gradle plugin](https://docs.dynatrace.com/docs/observe/digital-experience-classic/rum-classic/mobile-applications/instrument-android-app/instrumentation-via-plugin)
- [Configure the Android Gradle plugin](https://docs.dynatrace.com/docs/observe/digital-experience-classic/rum-classic/mobile-applications/instrument-android-app/instrumentation-via-plugin/configure-plugin-for-instrumentation)
- [OneAgent SDK for Android: custom actions, values, user tagging, manual startup](https://docs.dynatrace.com/docs/observe/digital-experience-classic/rum-classic/mobile-applications/instrument-android-app/instrumentation-via-oneagent-sdk/oneagent-sdk-for-android)
- [Data privacy and user opt-in for mobile apps](https://docs.dynatrace.com/docs/observe/digital-experience-classic/rum-classic/mobile-applications/additional-configuration/configure-rum-privacy-mobile)
- [Dynatrace Swift package `swift-mobile-sdk`](https://github.com/Dynatrace/swift-mobile-sdk)

## Firebase documentation

- [Get started with Remote Config on Android](https://firebase.google.com/docs/remote-config/android/get-started)
- [Get started with Remote Config on Apple platforms](https://firebase.google.com/docs/remote-config/ios/get-started)
- [Real-time Remote Config](https://firebase.google.com/docs/remote-config/real-time)

## Lab material

The solution of each section is a tag in [abrahama2383/VIPandNonVIP](https://github.com/abrahama2383/VIPandNonVIP):

| Tag | Section | Compare with the previous step |
|---|---|---|
| `base` | 2 | |
| `v1` | 4, 5 | [`base...v1`](https://github.com/abrahama2383/VIPandNonVIP/compare/base...v1) |
| `v2.0` | 6 | [`v1...v2.0`](https://github.com/abrahama2383/VIPandNonVIP/compare/v1...v2.0) |
| `v3.0` | 7 | [`v2.0...v3.0`](https://github.com/abrahama2383/VIPandNonVIP/compare/v2.0...v3.0) |

`main` is `base` plus the five service pages, which `v2.0` and `v3.0` also have.

To build a tag, check it out and apply the Kotlin fix from section 4:

```bash
git checkout v2.0
sed -i.bak 's/version "2.0.21"/version "2.2.10"/g' android/build.gradle.kts
```

The tags contain the application ID and beacon URL of the tenant the lab was built on. Replace them with yours in `android/build.gradle.kts` (`v1`), `MainActivity.kt` (`v2.0`, `v3.0`) and `ios/Info.plist`.

## Versions used to validate the lab (December 2026)

| Component | Version |
|---|---|
| Dynatrace | SaaS, RUM Classic |
| Dynatrace Android Gradle plugin / OneAgent | 8.351.1.1031 |
| Dynatrace iOS agent (`swift-mobile-sdk`) | 8.349.1 |
| Android Gradle Plugin / Kotlin | 8.7.3 / 2.2.10 |
| JDK for Gradle | 17 |
| Xcode / iOS simulator | 27.2 / iOS 27 |
| Firebase Android BoM / Firebase iOS SDK | 33.7.0 / 13.1.1 |
| Android emulator | `sdk_gphone64_arm64`, API 37 |

## Troubleshooting

| Symptom | Fix |
|---|---|
| `binary version of its metadata is 2.2.0, expected version is 2.0.0` | Set both Kotlin plugins to `2.2.10` (section 4) |
| Gradle fails with only `25.0.4` | Run Gradle with JDK 17, not the Java 25 bundled with Android Studio |
| No session after a few minutes | Wait up to 10 minutes. New sessions can take that long to show in the session list |
| A session you expected never arrives | The app was uninstalled before its data was sent. Install new builds over the old one |
| `category` is empty in USQL | The property was created after the session started, or the session hasn't ended yet |
| A Regular user still creates a session in section 6 | The agent was switched to `OFF` instead of not started, or `logout()` didn't call `shutdown()` before the Regular login |
| One *Anonymous* session on the first VIP login | Expected on a fresh install. See the warning in section 6 |
| iOS login says *Invalid username or password* | Clear the password field and type it again |
