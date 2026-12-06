In this section you get the app, build it on both platforms and log in once as a VIP and once as a Regular user. Nothing is monitored yet.

### 1. Clone the repository

```bash
git clone https://github.com/abrahama2383/VIPandNonVIP.git
cd VIPandNonVIP
```

You work on `main`. The tags `v1`, `v2.0` and `v3.0` are the solutions of sections 5, 6 and 7.

### 2. Build and run

=== "Android"

    Open the `android/` folder in Android Studio, or build from a terminal. Use **JDK 17**. Android Studio's bundled Java 25 is too new for Gradle 8.11, and the build fails with a message that contains only `25.0.4`.

    ```bash
    cd android
    export JAVA_HOME=/path/to/jdk-17   # on a Mac with Homebrew: /opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
    ./gradlew assembleDebug
    adb install -r app/build/outputs/apk/debug/app-debug.apk
    ```

    Start **Bank Demo** on the emulator.

=== "iOS"

    Open `ios/BankDemo.xcodeproj` in Xcode, choose an iPhone simulator and press **Run** (⌘R). The app needs iOS 17 or later.

### 3. Log in

There is no backend. The login rule is fixed:

| Username | Password | Category |
|---|---|---|
| `userN`, for example `user1` | same as the username | Regular |
| `vipN`, for example `vip7` | same as the username | VIP |

Anything else shows *Invalid username or password*. Use a new number for every login in this lab (`vip7`, `vip8`, …). Each username then appears only once in Dynatrace, which makes your sessions easy to find.

Log in as `vip7`, look at Home, tap **Logout**, and log in as `user1`:

<div class="grid" markdown>

![Login](img/2-getting-started/01-android-login.jpg){ width="200" }
![VIP home](img/2-getting-started/02-android-home-vip.jpg){ width="200" }
![Regular home](img/2-getting-started/03-android-home-regular.jpg){ width="200" }

</div>

The iOS app looks the same:

<div class="grid" markdown>

![iOS VIP home](img/2-getting-started/04-ios-home-vip.jpg){ width="200" }
![iOS Regular home](img/2-getting-started/05-ios-home-regular.jpg){ width="200" }

</div>

!!! tip "iOS simulator keyboard"
    With **I/O › Keyboard › Connect Hardware Keyboard** on, you type on the Mac keyboard and no on-screen keyboard appears. If the first login says *Invalid username or password* although you typed it right, clear the password field and type it again.

### 4. Find the code you will change

| File | What's in it |
|---|---|
| `android/build.gradle.kts` | Top-level Gradle file. The Dynatrace plugin goes here |
| `android/app/src/main/java/com/demo/bankdemo/MainActivity.kt` | Login and Home screens. `LoginScreen { user = it }` is where a login lands, `HomeScreen(...) { user = null }` is logout |
| `android/app/src/main/java/com/demo/bankdemo/Auth.kt` | The login rule and the `Category` enum |
| `ios/BankDemo/BankDemoApp.swift` | App entry point, Login and Home views, same two places for login and logout |
| `ios/BankDemo/Auth.swift` | The login rule and the `Category` enum |

<div class="grid cards" markdown>
- [Create the mobile app in Dynatrace :octicons-arrow-right-24:](3-create-mobile-app.md)
</div>
