A session called *Anonymous (1182722801)* doesn't help support find a customer. In this section you tag each session with the username and report the customer category, so that you can search and filter by both. The result is tag `v1`.

### 1. Tag the session on login

Write one function that runs right after a successful login.

=== "Android"

    ```kotlin title="android/app/src/main/java/com/demo/bankdemo/MainActivity.kt"
    /** Tags the Dynatrace session with the username and the VIP/Regular category. */
    private fun tagSession(user: BankUser) {
        Dynatrace.identifyUser(user.username)
        // Classic RUM: action value. Define "category" as a session property in the app settings.
        val action = Dynatrace.enterAction("Login")
        action.reportValue("category", user.category.label)
        action.leaveAction()
    }
    ```

=== "iOS"

    ```swift title="ios/BankDemo/BankDemoApp.swift"
    /// Tags the Dynatrace session with the username and the VIP/Regular category.
    private func tagSession(_ user: BankUser) {
        Dynatrace.identifyUser(user.username)
        // Classic RUM: action value. Define "category" as a session property in the app settings.
        let action = DTXAction.enter(withName: "Login")
        action?.reportValue(withName: "category", stringValue: user.category.rawValue)
        action?.leave()
    }
    ```

| Call | What it does |
|---|---|
| `identifyUser(username)` | Puts a **user tag** on the current session. The session list shows it instead of *Anonymous* |
| `enterAction("Login")` | Opens a custom action named `Login` |
| `reportValue("category", …)` | Attaches `VIP` or `Regular` to the action. The `category` property from section 3 copies it to the session |
| `leaveAction()` / `leave()` | Closes the action and queues it for the next beacon |

!!! tip "Use an ID, not personal data"
    Everyone who can see sessions in Dynatrace can see the user tag. The demo uses the username. A real app uses an internal customer ID or a hash, never an e-mail address, phone number or name.

### 2. End the session on logout

When one customer logs out and another logs in on the same device, the second customer must not land in the first customer's session. `endVisit()` closes the current session. The next action starts a new, untagged one.

### 3. Call both

=== "Android"

    In `setContent`, change the two callbacks:

    ```kotlin title="android/app/src/main/java/com/demo/bankdemo/MainActivity.kt" hl_lines="2-3"
    val current = user
    if (current == null) LoginScreen { tagSession(it); user = it }
    else HomeScreen(current) { Dynatrace.endVisit(); user = null }
    ```

=== "iOS"

    In `body`, change the two closures:

    ```swift title="ios/BankDemo/BankDemoApp.swift" hl_lines="3 5"
    WindowGroup {
        if let user {
            HomeView(user: user) { Dynatrace.endVisit(); self.user = nil }
        } else {
            LoginView { tagSession($0); self.user = $0 }
        }
    }
    ```

### 4. Run two customers

Build and run. Log in as `vip7`, open a service page, log out. Log in as `user1`, log out, and press **Home**. Do the same on the other platform with `vip8` and `user2`.

!!! warning "Don't uninstall the app before its data is sent"
    The agent keeps unsent data on the device. If you delete the app (or install the next version with *uninstall first*) right after a journey, that data is gone. Wait two minutes, or start the app once more, before you uninstall.

### 5. Result

After a few minutes, open **Session Segmentation** with a filter on your application. Each session now shows the username:

![Sessions with user tags](img/5-tag/01-session-list.jpg)

Open the `vip7` session. The **Events and actions** list shows the user tag next to the automatic touch actions and the custom `Login` action:

![Events and actions of vip7](img/5-tag/02-vip7-actions.jpg)

Expand the `Login` action and click **Perform waterfall analysis**. The **Reported values** table shows the category:

![Reported value category = VIP](img/5-tag/03-reported-value.jpg)

### 6. Query by category

The `category` session property is filled in when a session has **ended**: about 10 minutes after the last action, or right after `endVisit()` once its data has arrived. Open **User sessions query** (button at the top right of the session list) and run:

```sql
SELECT userId, stringProperties.category, startTime
FROM usersession
WHERE useraction.application = "vip_and_nonvip"
ORDER BY startTime DESC
```

![USQL result with category](img/5-tag/04-usql.jpg)

Sessions that are still *LIVE* don't appear here yet.

!!! question "Try it"
    Count the sessions per category, and switch the result to **Pie chart**: `SELECT stringProperties.category, COUNT(*) FROM usersession WHERE useraction.application = "vip_and_nonvip" GROUP BY stringProperties.category`. With every customer monitored, Regular customers make up most of the sessions in a real bank, and most of the license. The next section changes that.

<div class="grid cards" markdown>
- [Monitor VIP users only :octicons-arrow-right-24:](6-vip-only.md)
</div>
