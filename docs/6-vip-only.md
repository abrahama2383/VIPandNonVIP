The bank only wants to pay for VIP sessions. Dynatrace's traffic control can drop a random share of sessions, but it can't choose by customer. So the app decides: the agent no longer starts on app launch, and the app starts it after a **VIP** login only. A Regular user never starts it, sends nothing, and uses no license. The result is tag `v2.0`.

| Moment | v1 (section 5) | v2 (this section) |
|---|---|---|
| App start | Agent starts | Nothing |
| Login as VIP | Tag, `Login` action | Start agent, opt in, tag, `Login` action |
| Login as Regular | Tag, `Login` action | Nothing |
| Logout | `endVisit()` | `shutdown()` if the agent runs |

### 1. Turn off auto-start

=== "Android"

    Replace the `autoStart { … }` block. The application ID and beacon URL move into the code in the next step.

    ```kotlin title="android/build.gradle.kts" hl_lines="3"
    create("sampleConfig") {
        // The app starts the agent itself, only for VIP users (MainActivity.kt).
        autoStart.enabled(false)
        userOptIn(true)
    }
    ```

    Also remove the `Dynatrace.applyUserPrivacyOptions(…)` call from `onCreate()`. The agent isn't running there any more.

=== "iOS"

    Add one key to `ios/Info.plist`:

    ```xml title="ios/Info.plist"
    <key>DTXAutoStart</key>
    <false/>
    ```

    Also remove the `init()` you added in section 4. The agent isn't running there any more.

### 2. Start the agent for VIP users

Replace `tagSession` with a small `Monitoring` object that decides on login and cleans up on logout.

=== "Android"

    ```kotlin title="android/app/src/main/java/com/demo/bankdemo/MainActivity.kt"
    import android.app.Activity
    import com.dynatrace.android.agent.conf.DynatraceConfigurationBuilder

    private object Monitoring {
        private var started = false

        fun login(activity: Activity, user: BankUser) {
            if (user.category != Category.VIP) return
            if (!started) {
                Dynatrace.startup(
                    activity,
                    DynatraceConfigurationBuilder("<YOUR_APPLICATION_ID>", "<YOUR_BEACON_URL>")
                        .withUserOptIn(true)
                        .withStartupLoadBalancing(true)
                        .buildConfiguration(),
                )
                started = true
            }
            // Demo only: a real app must ask the user before opting in.
            Dynatrace.applyUserPrivacyOptions(
                UserPrivacyOptions.builder()
                    .withDataCollectionLevel(DataCollectionLevel.USER_BEHAVIOR)
                    .withCrashReportingOptedIn(true)
                    .build()
            )
            Dynatrace.identifyUser(user.username)
            val action = Dynatrace.enterAction("Login")
            action.reportValue("category", user.category.label)
            action.leaveAction()
        }

        fun logout() {
            if (!started) return
            // Stop the agent: this ends the session, and a Regular user who logs in next sends nothing.
            Dynatrace.shutdown()
            started = false
        }
    }
    ```

    And in `setContent`:

    ```kotlin
    if (current == null) LoginScreen { Monitoring.login(this, it); user = it }
    else HomeScreen(current) { Monitoring.logout(); user = null }
    ```

=== "iOS"

    ```swift title="ios/BankDemo/BankDemoApp.swift"
    @MainActor
    enum Monitoring {
        private static var started = false

        static func login(_ user: BankUser) {
            guard user.category == .vip else { return }
            if !started {
                Dynatrace.startupWithInfoPlistSettings()
                started = true
            }
            // Demo only: a real app must ask the user before opting in.
            let privacy = Dynatrace.userPrivacyOptions()
            if privacy.dataCollectionLevel == .userBehavior {
                tagSession(user)
                return
            }
            privacy.dataCollectionLevel = .userBehavior
            privacy.crashReportingOptedIn = true
            // The opt-in applies asynchronously. Tag only after it lands.
            Dynatrace.applyUserPrivacyOptions(privacy) { _ in
                Task { @MainActor in tagSession(user) }
            }
        }

        private static func tagSession(_ user: BankUser) {
            Dynatrace.identifyUser(user.username)
            let action = DTXAction.enter(withName: "Login")
            action?.reportValue(withName: "category", stringValue: user.category.rawValue)
            action?.leave()
        }

        static func logout() {
            guard started else { return }
            // Deprecated since 8.303 with no replacement, but still works and allows a restart.
            Dynatrace.shutdown()
            started = false
        }
    }
    ```

    And in `body`:

    ```swift
    HomeView(user: user) { Monitoring.logout(); self.user = nil }
    // …
    LoginView { Monitoring.login($0); self.user = $0 }
    ```

    `startupWithInfoPlistSettings()` reads the same `DTX…` keys as auto-start, so the application ID and beacon URL stay in `Info.plist`.

### 3. Why `shutdown()` and not `OFF`

It looks simpler to keep the agent running and switch a Regular user to data collection level `OFF`. Don't. An `OFF` agent still sends a *Loading Bank Demo* event at every app start, and Dynatrace shows each one as an anonymous session. Only an agent that never started, or that was shut down, sends nothing.

### 4. Run it

Install the new build **over** the old one, so that unsent data from section 5 isn't lost. Then:

1. Log in as `user3` (Regular), open a service page, log out.
2. Log in as `vip9` (VIP), open a service page, log out.
3. Repeat on the other platform with `user4` and `vip10`.

### 5. Result

After a few minutes the session list shows `vip9` and `vip10`, but no `user3` or `user4`:

![Only VIP sessions](img/6-vip-only/01-session-list.jpg)

The `vip9` session has the same user tag and `Login` action as in section 5:

![vip9 actions](img/6-vip-only/02-vip9-actions.jpg)

!!! warning "One anonymous session on the first VIP login"
    The list above also has one *Anonymous* session, started at the same second as `vip9`. With user opt-in, the agent starts at `OFF` and needs a moment to switch to `USER_BEHAVIOR`. The first start on a device sends that *Loading* event before the switch. The level is saved, so later VIP logins on the same device start at `USER_BEHAVIOR` and send no extra session. The lab saw this on Android.

!!! note "The last actions can arrive late"
    `shutdown()` stops the agent without waiting for its next send. In the lab, the `vip9` *Touch on Transfer* and *Touch on Logout* actions reached Dynatrace only when the next VIP login started the agent again. If you need them sooner, keep the app in the foreground for two minutes before you log out.

!!! abstract "What you give up"
    The agent starts at login, so it misses the app start and everything on the login screen. Crashes before login or during a Regular session are not reported either. That is the trade for not paying for Regular sessions.

<div class="grid cards" markdown>
- [Control it with Firebase Remote Config :octicons-arrow-right-24:](7-remote-config.md)
</div>
