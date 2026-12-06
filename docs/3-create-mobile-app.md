Every monitored app has an **application ID** in Dynatrace. The agent sends it with every beacon so that Dynatrace knows which app the data belongs to. One application can take data from both the Android and the iOS app. In this section you create the application, choose what it captures and define the `category` session property.

### 1. Create the application

1. Open **Mobile** from the app launcher (search for "Mobile").
2. Click **Create mobile app**, enter a name such as `vip_and_nonvip` and click **Create mobile app**.

Dynatrace opens **Application settings › Enablement and cost control** for the new app.

### 2. Choose what to capture

| Setting | Value | Why |
|---|---|---|
| Enable Real User Monitoring Classic | on | This lab uses the classic session views and classic session properties |
| Enable New Real User Monitoring Experience | off | Not needed for this lab. The `category` property below is a classic feature |
| Cost and traffic control (RUM) | 100 % | Capture every session the app sends. The app itself decides who is monitored |
| Session Replay | optional | Not used in this lab |

Click **Save changes**.

![Enablement and cost control](img/3-create-app/01-enablement.jpg)

!!! note "Traffic control versus this lab"
    *Cost and traffic control* drops a random share of sessions on the Dynatrace side. It can't choose **which** users to keep. That's why this lab makes the decision in the app: Regular users never start the agent, so their sessions are never sent or counted.

### 3. Define the `category` session property

In section 5 the app reports the customer category as a value on a custom action named `Login`. Dynatrace only turns such a value into something you can filter on when you define it as a property.

1. In the application settings, open **Session and user action properties**.
2. Click **Add property** and fill in:

    | Field | Value |
    |---|---|
    | Expression type | SDK reported value |
    | Data type | String, max 100 chars |
    | Name | `category`, exactly the name the app passes to `reportValue` |
    | Display name | `category` |
    | Key | `category` |
    | Store as session property | on |
    | Aggregation type | Last value |

3. Click **Save property**.

![Session property category](img/3-create-app/02-session-property.jpg)

!!! warning "Define it before the data arrives"
    Dynatrace only fills a property for sessions that start **after** you saved it. Earlier sessions keep the reported value on the action, but the session property stays empty.

### 4. Copy the application ID and the beacon URL

Open **Instrumentation wizard**, choose **Android** (or **iOS**), and copy two values:

- the **application ID** (a UUID)
- the **beacon URL**, which ends in `/mbeacon`

Both platforms use the same two values. In the code of the next sections they appear as `<YOUR_APPLICATION_ID>` and `<YOUR_BEACON_URL>`.

<div class="grid cards" markdown>
- [Instrument the app :octicons-arrow-right-24:](4-instrument.md)
</div>
