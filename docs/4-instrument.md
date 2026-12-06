Now you add the Dynatrace agent to both apps. In this version the agent starts automatically when the app starts, for every user. Section 6 changes that.

### 1. Add the agent

=== "Android"

    The **Dynatrace Android Gradle plugin** instruments the app at build time. Add it to the **top-level** `android/build.gradle.kts`:

    ```kotlin title="android/build.gradle.kts" hl_lines="1-8 11-12 15-28"
    buildscript {
        repositories {
            mavenCentral()
        }
        dependencies {
            classpath("com.dynatrace.tools.android:gradle-plugin:8.+")
        }
    }

    plugins {
        id("com.android.application") version "8.7.3" apply false
        id("org.jetbrains.kotlin.android") version "2.2.10" apply false
        id("org.jetbrains.kotlin.plugin.compose") version "2.2.10" apply false
    }

    apply(plugin = "com.dynatrace.instrumentation")

    configure<com.dynatrace.tools.android.dsl.DynatraceExtension> {
        configurations {
            create("sampleConfig") {
                autoStart {
                    applicationId("<YOUR_APPLICATION_ID>")
                    beaconUrl("<YOUR_BEACON_URL>")
                }
                userOptIn(true)
                agentBehavior.startupLoadBalancing(true)
            }
        }
    }
    ```

    | Setting | What it does |
    |---|---|
    | `autoStart { … }` | The agent starts by itself when the app starts and sends to your application |
    | `userOptIn(true)` | The agent sends nothing until the app applies the user's privacy choice (next step) |
    | `agentBehavior.startupLoadBalancing(true)` | Spreads the agents over the beacon cluster nodes. Recommended for SaaS |

    !!! warning "Kotlin 2.2 is required"
        Plugin version `8.+` resolves to 8.351 or later, which is built with Kotlin 2.2. With the repository's Kotlin 2.0.21 the build stops with *Module was compiled with an incompatible version of Kotlin. The binary version of its metadata is 2.2.0, expected version is 2.0.0*. That's why the two Kotlin plugin versions above are `2.2.10`.

=== "iOS"

    1. In Xcode choose **File › Add Package Dependencies…**, enter `https://github.com/Dynatrace/swift-mobile-sdk.git`, keep **Up to Next Major Version** and add the product **Dynatrace** to the **BankDemo** target.
    2. Create `ios/Info.plist` with your two values:

        ```xml title="ios/Info.plist"
        <?xml version="1.0" encoding="UTF-8"?>
        <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
        <plist version="1.0">
        <dict>
            <key>DTXApplicationID</key>
            <string><YOUR_APPLICATION_ID></string>
            <key>DTXBeaconURL</key>
            <string><YOUR_BEACON_URL></string>
            <key>DTXUserOptIn</key>
            <true/>
            <key>DTXStartupLoadBalancing</key>
            <true/>
        </dict>
        </plist>
        ```

    3. Select the **BankDemo** target › **Build Settings**, search for *Info.plist File* and set it to `Info.plist`. Xcode merges this file with the keys it generates.

    The agent reads the `DTX…` keys at launch and starts by itself. `DTXUserOptIn` has the same meaning as on Android: nothing is sent until the app applies the user's privacy choice.

### 2. Apply the privacy choice

With user opt-in on, the agent starts at data collection level `OFF`. A real app shows a consent screen first. The demo applies the choice in code.

=== "Android"

    In `MainActivity.onCreate()`, before `setContent`:

    ```kotlin title="android/app/src/main/java/com/demo/bankdemo/MainActivity.kt" hl_lines="1-3 8-15"
    import com.dynatrace.android.agent.Dynatrace
    import com.dynatrace.android.agent.conf.DataCollectionLevel
    import com.dynatrace.android.agent.conf.UserPrivacyOptions

        override fun onCreate(savedInstanceState: Bundle?) {
            super.onCreate(savedInstanceState)
            // Demo only: a real app must ask the user before opting in.
            Dynatrace.applyUserPrivacyOptions(
                UserPrivacyOptions.builder()
                    .withDataCollectionLevel(DataCollectionLevel.USER_BEHAVIOR)
                    .withCrashReportingOptedIn(true)
                    .build()
            )
            setContent { /* … */ }
        }
    ```

=== "iOS"

    Add an `init()` to `BankDemoApp`:

    ```swift title="ios/BankDemo/BankDemoApp.swift" hl_lines="2 7-13"
    import SwiftUI
    import Dynatrace

    @main
    struct BankDemoApp: App {
        @State private var user: BankUser?

        init() {
            // Demo only: a real app must ask the user before opting in.
            let privacy = Dynatrace.userPrivacyOptions()
            privacy.dataCollectionLevel = .userBehavior
            privacy.crashReportingOptedIn = true
            Dynatrace.applyUserPrivacyOptions(privacy) { _ in }
        }
        // …
    }
    ```

| Level | What the agent sends |
|---|---|
| `OFF` | Almost nothing, but still a *Loading* event per app start. Remember this for section 6 |
| `PERFORMANCE` | Actions and crashes, but no user tag and no reported values |
| `USER_BEHAVIOR` | Everything, including the user tag from the next section |

The agent saves the choice on the device, so it applies to every later start too.

### 3. Build and run

Build and start the app, log in as `vip1` and log out again. Then press **Home** on the emulator or simulator. The agent sends its data in batches, about every two minutes, so give it a moment before you look.

After a few minutes, open **Session Segmentation** (or **Mobile › vip_and_nonvip › Analyze user sessions**) with a filter on your application. You see a session for your device, named *Anonymous* plus a number. The next section puts the username there.

<div class="grid cards" markdown>
- [Tag the user and the category :octicons-arrow-right-24:](5-tag-user-category.md)
</div>
