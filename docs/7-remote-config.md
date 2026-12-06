In section 6 the rule *VIP only* is in the code. To monitor Regular users for a day, for example during an incident, you'd have to ship a new app. In this optional section **Firebase Remote Config** holds the rule instead. The app reads a parameter at login and starts Dynatrace only for the categories it lists. The result is tag `v3.0`.

| `monitored_categories` | Who is monitored |
|---|---|
| `VIP` | VIP only, same as section 6. Also the built-in default |
| `VIP,Regular` | Everyone |
| empty | Nobody |

Remote Config is free on the Firebase **Spark** plan, and the app doesn't need Google Analytics.

### 1. Create the Firebase project

1. Open the [Firebase console](https://console.firebase.google.com/) and click **Create a project**. Google Analytics is not needed, you can switch it off.
2. Add an **Android** app with package name `com.demo.bankdemo`. Download `google-services.json` and put it in `android/app/`.
3. Add an **Apple** app with bundle ID `com.demo.BankDemo`. Download `GoogleService-Info.plist` and put it in `ios/BankDemo/`. The Xcode project uses a synchronized folder, so the file is picked up without further steps.

Both files are specific to your project. Add them to `.gitignore`:

```text title=".gitignore"
android/app/google-services.json
ios/BankDemo/GoogleService-Info.plist
```

### 2. Add the parameter

In the console open **Run › Remote Config**, click **Create configuration** (or **Add parameter**) and add:

| Field | Value |
|---|---|
| Parameter name | `monitored_categories` |
| Data type | String |
| Default value | `VIP` |
| Description | Comma-separated categories that start Dynatrace: VIP, Regular |

Click **Save**, then **Publish changes**.

![Remote Config parameter](img/7-remote-config/1-current-value.jpg)

### 3. Add the Firebase SDK

=== "Android"

    ```kotlin title="android/build.gradle.kts" hl_lines="5"
    plugins {
        id("com.android.application") version "8.7.3" apply false
        id("org.jetbrains.kotlin.android") version "2.2.10" apply false
        id("org.jetbrains.kotlin.plugin.compose") version "2.2.10" apply false
        id("com.google.gms.google-services") version "4.4.2" apply false
    }
    ```

    ```kotlin title="android/app/build.gradle.kts" hl_lines="5 10-11"
    plugins {
        id("com.android.application")
        id("org.jetbrains.kotlin.android")
        id("org.jetbrains.kotlin.plugin.compose")
        id("com.google.gms.google-services") // reads app/google-services.json
    }
    // …
    dependencies {
        // …
        implementation(platform("com.google.firebase:firebase-bom:33.7.0"))
        implementation("com.google.firebase:firebase-config")
    }
    ```

=== "iOS"

    **File › Add Package Dependencies…**, enter `https://github.com/firebase/firebase-ios-sdk.git` (validated with 13.1.1) and add the products **FirebaseCore** and **FirebaseRemoteConfig** to the **BankDemo** target.

### 4. Read the parameter at login

Extend `Monitoring` from section 6: set up Remote Config when the app starts, and replace the fixed VIP check with a lookup.

=== "Android"

    ```kotlin title="android/app/src/main/java/com/demo/bankdemo/MainActivity.kt"
    import com.google.firebase.Firebase
    import com.google.firebase.remoteconfig.ConfigUpdate
    import com.google.firebase.remoteconfig.ConfigUpdateListener
    import com.google.firebase.remoteconfig.FirebaseRemoteConfigException
    import com.google.firebase.remoteconfig.remoteConfig

    // In MainActivity.onCreate(), before setContent:
    Monitoring.setUpRemoteConfig()

    private object Monitoring {
        private const val KEY = "monitored_categories"

        fun setUpRemoteConfig() {
            val remoteConfig = Firebase.remoteConfig
            // Used until the first fetch succeeds, and when offline: behave like section 6.
            remoteConfig.setDefaultsAsync(mapOf(KEY to "VIP"))
            // Demo: fetch(0) skips the cache on every launch. Use 3600 or more in production.
            remoteConfig.fetch(0).addOnSuccessListener { remoteConfig.activate() }
            // Real-time updates: a value published in the console applies from the next login.
            remoteConfig.addOnConfigUpdateListener(object : ConfigUpdateListener {
                override fun onUpdate(configUpdate: ConfigUpdate) { remoteConfig.activate() }
                override fun onError(error: FirebaseRemoteConfigException) {}
            })
        }

        private fun isMonitored(category: Category) =
            Firebase.remoteConfig.getString(KEY).split(",")
                .any { it.trim().equals(category.label, ignoreCase = true) }

        fun login(activity: Activity, user: BankUser) {
            if (!isMonitored(user.category)) return
            // … the rest as in section 6
        }
        // logout() as in section 6
    }
    ```

    !!! tip "Why `fetch(0)` and not `fetchAndActivate()`"
        With `setConfigSettingsAsync(minimumFetchInterval = 0)` followed by `fetchAndActivate()`, the fetch can start before the new setting applies and still use the default 12-hour cache. `fetch(0)` sets the cache age on the call itself.

=== "iOS"

    ```swift title="ios/BankDemo/BankDemoApp.swift"
    import FirebaseCore
    import FirebaseRemoteConfig

    // In BankDemoApp:
    init() {
        FirebaseApp.configure()
        Monitoring.setUpRemoteConfig()
    }

    // In Monitoring:
    private static let key = "monitored_categories"

    static func setUpRemoteConfig() {
        let remoteConfig = RemoteConfig.remoteConfig()
        let settings = RemoteConfigSettings()
        // Demo: fetch on every launch. Use 3600 or more in production.
        settings.minimumFetchInterval = 0
        remoteConfig.configSettings = settings
        // Used until the first fetch succeeds, and when offline: behave like section 6.
        remoteConfig.setDefaults([key: "VIP" as NSObject])
        remoteConfig.fetchAndActivate { _, _ in }
        // Real-time updates: a value published in the console applies from the next login.
        remoteConfig.addOnConfigUpdateListener { _, error in
            if error == nil { RemoteConfig.remoteConfig().activate { _, _ in } }
        }
    }

    private static func isMonitored(_ category: Category) -> Bool {
        RemoteConfig.remoteConfig()[key].stringValue
            .split(separator: ",")
            .contains { $0.trimmingCharacters(in: .whitespaces).caseInsensitiveCompare(category.rawValue) == .orderedSame }
    }

    static func login(_ user: BankUser) {
        guard isMonitored(user.category) else { return }
        // … the rest as in section 6
    }
    ```

The decision happens at **login**. A user who is already logged in keeps the current state until logout.

### 5. Run it with the default `VIP`

Build, install over the previous version and run the same journey as in section 6 with new names: `user5` and `vip11` on Android, `user6` and `vip12` on iOS. Only the VIP sessions arrive:

![Only VIP sessions with Remote Config VIP](img/7-remote-config/7-session-list.jpg)

!!! note "Logcat warning you can ignore"
    Android logs `FirebaseRemoteConfig: Could not update ABT experiments ... The Analytics SDK is not available`. A/B testing needs Analytics. Remote Config itself works without it.

To check which value the Android app activated, read its cache on a debug build:

```bash
adb shell run-as com.demo.bankdemo sh -c 'cat files/frc_*_firebase_activate.json'
```

```json
{"configs_key":{"monitored_categories":"VIP"}, …, "template_version_number_key":2, …}
```

### 6. Change who is monitored, without a release

1. In **Remote Config**, click the pencil icon of `monitored_categories`.

    ![Edit parameter](img/7-remote-config/2-edit-parameter.jpg)

2. Change the default value and click **Save**. This only creates a draft. The screenshots go from `VIP,Regular` back to `VIP`. For this step, do the opposite: set `VIP,Regular`.

    ![Set the value](img/7-remote-config/3-set-value-VIP.jpg)

3. A banner says *Changes are pending publish*. Click **Publish changes**, and confirm in the dialog.

    ![Pending publish](img/7-remote-config/4-pending-publish.jpg)

    ![Publish dialog](img/7-remote-config/5-publish-dialog.jpg)

4. The list shows the new value and a new config version.

    ![Published](img/7-remote-config/6-published-version-2.jpg)

Log out and log in as `user7`. The app received the update in real time, so this Regular user now starts the agent and gets a session. Set the value back to `VIP` when you're done. To undo a change, the history (clock) icon next to **Add parameter** rolls back to an earlier version.

!!! tip "More than one rule"
    Remote Config **conditions** can target a platform, an app version, a country or a random percentage of users. For example: `VIP` for everyone, plus `VIP,Regular` for 10 % of users, to keep a small sample of Regular sessions for comparison.

<div class="grid cards" markdown>
- [Resources :octicons-arrow-right-24:](resources.md)
</div>
