A bank wants Dynatrace on its mobile app, but the license is counted per user session, and most sessions come from customers the bank doesn't need to watch closely. In this hands-on lab you instrument a small banking demo app on **Android and iOS**, tag every session with the user and the customer category, and then change the app so that **only VIP customers start the Dynatrace agent**. Regular customers create no session and use no license. In the last section, **Firebase Remote Config** decides which categories are monitored, so you can change it without releasing a new app.

The app has a login screen and a Home screen with a savings account, recent transactions and five service pages. `vipN` users are VIP, `userN` users are Regular. Every step was validated in December 2026 on an Android emulator (API 37) and an iOS 27 simulator against a Dynatrace SaaS tenant.

By the end of the lab, you'll know how to:

- Create a mobile app in Dynatrace and define a session property
- Add the Dynatrace Android Gradle plugin and the iOS Swift package to an app
- Apply the user privacy opt-in that the agent waits for before it sends data
- Tag a session with `identifyUser` and report a value with a custom action
- Find sessions by user tag and query them by a session property with USQL
- Turn off auto-start and start the agent from code, only for chosen users
- End monitoring on logout with `shutdown()`, and avoid the traps that still create sessions
- Drive the decision from Firebase Remote Config, with real-time updates

## The versions you build

Each lab section ends at a tag in the [VIPandNonVIP](https://github.com/abrahama2383/VIPandNonVIP) repository. If you get stuck, compare your code with the tag.

| Section | Tag | What the app does |
|---|---|---|
| 2 | `main` (`base` + service pages) | Plain app, no monitoring |
| 4–5 | `v1` | Agent starts on app launch, every session tagged with the username and category |
| 6 | `v2.0` | Agent starts only for VIP users and stops on logout |
| 7 | `v3.0` | Firebase Remote Config chooses the monitored categories |

!!! warning "The tags need one fix to build on Android"
    The tags use Kotlin 2.0.21. The Gradle plugin version `8.+` now resolves to 8.351, which needs Kotlin 2.2. Section 4 shows the fix. Apply it again whenever you check out a tag to build it.

## Prerequisites

- A Dynatrace SaaS tenant where you can create a mobile application and change its settings
- A Mac with Xcode (validated with Xcode 27.2 and an iPhone simulator on iOS 27) for the iOS part
- Android Studio (validated with 2026.2) and an Android emulator, plus JDK 17
- Git
- Internet access from the emulator and the simulator to your tenant's beacon endpoint (`*.bf.dynatrace.com`)
- For section 7 only: a Google account to create a free Firebase project

You can do the lab on one platform only. Every code step has an **Android** and an **iOS** tab.

!!! info "Time needed"
    About 90 minutes for both platforms, plus 20 minutes for section 7. Part of that is waiting: new sessions take 2 to 10 minutes to show up in the session list.

<div class="grid cards" markdown>
- [Yes! Let's begin :octicons-arrow-right-24:](2-getting-started.md)
</div>
