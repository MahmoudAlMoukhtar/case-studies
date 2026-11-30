# Card payment plugin for a Capacitor app (Android)

**A Capacitor plugin that lets a hybrid Android app take card payments and refunds on a card
terminal, either through the terminal vendor's payment app or directly over USB serial.**

| | |
| --- | --- |
| Role | Design, implementation |
| When | April 2025 to May 2026, in short bursts (11 commits) |
| Stack | Capacitor 7, TypeScript, Java 17 (Android), the terminal vendor's Java SDK, usb-serial-for-android, Gson |
| Status | **Tested on the real card terminal: payments over USB succeeded.** Android only (iOS is a stub). No automated tests |
| Code | Private (company work) |

## The problem

A cashier app built with web technology (Ionic and Capacitor) had to take card payments on a
terminal. The web layer cannot reach USB devices or start other apps, and the terminal vendor
ships its integration as a Java library plus a payment app of its own. The app needed a native
bridge with a small JavaScript API.

## Architecture

```mermaid
flowchart LR
    subgraph app["Cashier app (Ionic, Angular)"]
        ui["Checkout screen"]
    end
    subgraph plugin["Payment plugin"]
        ts["TypeScript API<br/>and web fallback"]
        java["Android plugin class"]
        check["Result check"]
        sdk["Vendor SDK<br/>(closed source)"]
        adapter["USB serial transport<br/>(usb-serial-for-android)"]
    end
    vendorApp["Vendor payment app<br/>(same device)"]
    terminal["Card terminal"]

    ui -- "startPayment, startUsbPayment" --> ts
    ts -- "Capacitor bridge" --> java
    java -- "Route 1: explicit Intent" --> vendorApp
    vendorApp -- "result broadcast" --> check
    check --> java
    java -- "Route 2" --> sdk
    sdk -- "pluggable transport" --> adapter
    adapter -- "Android USB host API" --> terminal
    java -. "progress events" .-> ui
```

The web layer sees one plugin with a typed API. Underneath, the Android class picks one of two
routes to the terminal, and every result goes back through the Capacitor bridge as a resolved or
rejected promise.

## API at a glance

| Call | What it does | Resolves with |
| --- | --- | --- |
| `startPayment({ amount })` | Sale through the vendor's payment app | `{ status, data }` |
| `startUsbPayment({ amount })` | Sale directly over USB serial | `{ status, transactionId, data }` |
| `refundUsbPayment(...)` | Voids an earlier sale, by receipt number and amount, over USB | `{ status, data }` |
| `usbPaymentProgress` event | `{ stage, message }` for each step of a USB payment | |
| error event | `{ stage, message, detail }` when handling a USB event fails | |

`status` is `approved` or `declined`, and `data` carries the terminal's full reply as JSON, so
support can see exactly what the terminal said. Anything that stops the flow, such as no USB
device or a reply that cannot be parsed, rejects the promise instead.

## Route 1: through the vendor's payment app

```mermaid
sequenceDiagram
    autonumber
    participant App as Cashier app (JS)
    participant P as Plugin (Android)
    participant V as Vendor payment app
    App->>P: startPayment({ amount })
    P->>P: register a one-shot result receiver
    P->>V: explicit Intent with the sale details,<br/>a transaction ID and where to reply
    Note over V: The customer pays<br/>in the vendor's app
    V-->>P: result broadcast (JSON)
    P->>P: check the result, unregister the receiver
    P-->>App: approved or declined, with the reply
```

- **An explicit Intent** names the vendor app's payment screen and carries the transaction type,
  amount, tip, and a transaction ID built from the device's Android ID and a timestamp. It also
  carries a reply action and the cashier app's package name, so the vendor app knows where to send
  the result.
- **A one-shot broadcast receiver** is registered for each payment, as an exported receiver because
  the reply comes from another app. It unregisters itself in a `finally` block after the first
  reply, whatever happens.
- **A missing app fails fast.** If no activity resolves for the Intent, the call rejects with a
  clear "not installed" message instead of doing nothing.

## Route 2: directly over USB serial

```mermaid
sequenceDiagram
    autonumber
    participant App as Cashier app (JS)
    participant P as Plugin (Android)
    participant SDK as Vendor SDK
    participant T as USB transport
    participant Term as Card terminal
    App->>P: startUsbPayment({ amount })
    P-->>App: progress: opening the connection
    P->>SDK: terminal info request
    SDK->>T: open
    T->>T: find the first USB serial driver, open its port
    alt no USB permission yet
        T->>T: ask Android for permission
        P-->>App: reject, retry once access is allowed
    else permission granted
        SDK->>Term: info request, through the transport
        Term-->>SDK: terminal info
        P-->>App: progress: sending the sale
        P->>SDK: sale with the amount and a transaction ID
        SDK->>Term: sale, through the transport
        Term-->>SDK: result
        SDK-->>P: response object
        P-->>App: status, transaction ID and the reply as JSON
    end
```

- **The vendor's SDK was built for desktop serial ports.** It accepts a pluggable transport (open,
  connect, send, receive, disconnect), so I implemented that transport on Android's USB host API
  through usb-serial-for-android. The SDK runs unchanged on a phone.
- **Device discovery** uses the library's default prober, which recognises the common USB-to-serial
  chips, and opens the first driver it finds.
- **USB permission** is requested with a `PendingIntent` (immutable on Android 12 and later). A
  receiver registered at plugin load reports attach events and permission answers as progress
  events, so the app can tell the cashier what is happening.
- **Every send and receive is logged as a hex dump**, so the traffic on the link can be read during
  bring-up.
- **Refunds** use the same path with a void request that names the original receipt.

## Checking the result

The payment-app route does not trust a single field. A reply counts as approved only when every
check passes:

```mermaid
flowchart LR
    r["Reply from the<br/>payment app"] --> parse{"JSON?"}
    parse -- no --> rej["Reject the call"]
    parse -- yes --> c1{"Terminal<br/>status OK?"}
    c1 -- yes --> c2{"Amount<br/>matches?"}
    c2 -- yes --> c3{"Host code<br/>00?"}
    c3 -- yes --> c4{"Auth code<br/>6 chars?"}
    c4 -- yes --> c5{"RRN<br/>12 chars?"}
    c5 -- yes --> ok["Approved"]
    c1 -- no --> dec["Declined, reply attached"]
    c2 -- no --> dec
    c3 -- no --> dec
    c4 -- no --> dec
    c5 -- no --> dec
```

The authorisation code (6 characters) and the retrieval reference number, RRN (12 characters), are
checked against their standard ISO 8583 lengths, and `00` is the ISO 8583 "approved" code, so a
truncated or empty reply cannot pass as an approval.

## Key decisions

- **Check the amount, not only the response code.** A reply that says approved for a different
  amount is treated as declined.
- **Adapt the SDK instead of changing it.** Implementing its transport interface kept the vendor's
  code untouched; all the Android-specific work lives in one adapter class.
- **Keep experiments out of the public API.** While bringing up the USB link I tried four variants
  of the connection and send sequence. Once the flow was settled, the variants moved into
  test-only code marked as never for production, so the app can only call the settled method.
- **Keep the vendor's SDK out of the repository.** It is confidential, so it stays out of git, and
  a `preBuild` check stops the build with a message naming the missing file instead of failing
  somewhere obscure.

## Packaging and build

- **JavaScript:** TypeScript definitions plus a web implementation. In a browser, `startPayment`
  returns a mock approval and the USB methods reject as not supported, so the app's screens could
  be built without a terminal. Rollup builds browser and CommonJS bundles next to the ES modules,
  and the API docs are generated from the TypeScript comments.
- **Android:** a library module (Android Gradle Plugin 8, Java 17, compileSdk 35, minSdk 23, both
  overridable by the host app) with usb-serial-for-android, Gson, and the vendor's jar from a
  git-ignored folder.
- **iOS:** Swift Package Manager and CocoaPods stubs, so the plugin installs in a cross-platform app.
  No payment methods are registered on iOS.

## Results

- **Tested on the real card terminal, and it worked.** Payments over the USB route succeeded from
  the Android cashier app. It is the payment integration in this body of work proven on the real
  terminal; the bridge and the diagnostics app have so far run against a simulator and an emulator.
- Its serial setup became the reference for the later
  [diagnostics app](android-card-terminal-diagnostics.md) and
  [Windows bridge](web-pos-card-terminal-bridge.md).

## Looking back

This was my first payment integration, and the later projects fixed what it lacked:

- **No automated tests.** It was tested by hand, in the app, on the real terminal. The diagnostics
  app and the bridge run the vendor's SDK against a scripted fake terminal (37 and 66 tests), and
  this plugin would need the same before further changes.
- **No "unknown" outcome.** A payment here ends approved or declined. The later projects add an
  *unknown* state for a sale whose outcome cannot be known, which blocks new payments until a
  person checks the terminal.
- **The USB route blocks the plugin thread.** It runs the whole payment synchronously inside the
  plugin method, and Capacitor runs plugin methods on one shared background thread, so other
  plugin calls in the app wait behind a payment. A worker thread per payment would fix that.
- **The two routes check results differently.** The USB route accepts on the host response code
  alone. Both should share the full check above.
- **The installed-app check depends on package visibility.** Since Android 11, an app can only see
  another app it declares in its manifest. The plugin should declare that query itself rather than
  rely on the host app.
- **The TypeScript API and the native code drifted apart.** Some options declared in TypeScript
  are not read on the Android side. My later Capacitor plugin checks its TypeScript contract
  against both native implementations in its tests for this reason.

## What I learned

- Writing a Capacitor plugin: the JavaScript contract, the Android side, events and a web fallback.
- USB serial on Android: finding the device, permissions, and running a desktop-oriented SDK over
  it through an adapter.
- Calling another Android app for a result, and checking that result instead of trusting it.
