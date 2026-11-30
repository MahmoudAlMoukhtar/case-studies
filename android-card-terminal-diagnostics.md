# Card terminal diagnostics app (Android)

**An Android tool for bringing up and diagnosing the link between a phone and a card terminal over
Bluetooth or USB, with a live log a support engineer can copy and share.**

| | |
| --- | --- |
| Role | Design, implementation, tests |
| When | November 2026, 6 working days (17 commits) |
| Stack | Java 17, Android SDK (minSdk 24, target 35, no AndroidX), Bluetooth Classic RFCOMM, the terminal vendor's Java SDK, usb-serial-for-android |
| Status | Built and checked on an emulator; **not yet run against the real terminal or printer** |
| Code | Private (company work) |

## The problem

The team needed to take card payments over Bluetooth from a terminal whose vendor documented a USB
connection, without knowing whether Bluetooth would work at all. Trying it inside the real product
would mix two unknowns. The question needed a small, separate tool that shows exactly what happens
on the link, and that cannot accidentally charge a card twice while doing it.

## Architecture

```mermaid
flowchart TB
    subgraph screens["Screens"]
        direction LR
        full["Full: every<br/>diagnostic control"]
        simple["Simple: connect,<br/>test, sale, print"]
    end
    subgraph core["Android-free core"]
        direction LR
        runner["Payment runner<br/>(one worker thread)"] --> sdk["Vendor SDK<br/>(closed source)"] --> seam["Transport seam"]
        log["Diagnostic log<br/>(every layer reports here)"]
    end
    subgraph android["Android layer"]
        direction LR
        store[("Pending-payment<br/>lock")]
        bt["Bluetooth RFCOMM<br/>transport"]
        usb["USB serial<br/>transport"]
        printer["Printer client"]
    end
    screens --> runner
    screens --> printer
    runner --> store
    seam --> bt
    seam --> usb
    bt --> terminal["Card terminal"]
    usb --> terminal
    printer --> tp["Thermal printer<br/>(separate link)"]
```

- **Two variants, one core.** Gradle product flavors build a *full* app with every diagnostic
  control (transport choice, raw traffic, per-transaction mode, log filters) and a *simple* app with
  only connect, test connection, sale and test print, for someone testing in a shop. They have
  different application IDs, so both can be installed side by side.
- **The core has no Android imports.** The runners, result classification, log and masking compile
  against plain Java, which is what lets the tests run the vendor's real SDK on a desktop JVM. The
  same core later became the heart of the [Windows bridge](web-pos-card-terminal-bridge.md).
- **The runner and printer are process-wide**, held by the `Application` class, so a connection and
  a running payment survive the screen being recreated (rotation, for example).

## Bringing up Bluetooth, step by step

The app is built to answer "does the terminal accept this link at all?" in a fixed order, with a
stop rule instead of guesswork:

```mermaid
flowchart TD
    pair["Pair the terminal<br/>(system pairing dialog)"] --> sdp["Fetch its service list (SDP)<br/>and keep it as evidence"]
    sdp --> pick["Pick a service UUID,<br/>secure RFCOMM"]
    pick --> conn{"Socket<br/>connects?"}
    conn -- yes --> probe{"Connection test<br/>answered?"}
    probe -- yes --> info{"Terminal info<br/>request succeeds?"}
    info -- yes --> ready["Payments enabled<br/>on this connection"]
    conn -- no --> next{"Another UUID<br/>to try?"}
    probe -- no --> next
    next -- yes --> pick
    next -- no --> vendor["Stop: send the service list<br/>and the log to the vendor"]
    ready -. "control experiment" .-> usbtest["Repeat over USB: if USB works<br/>and Bluetooth does not,<br/>the link is the problem"]
```

- **Discovery and pairing** use the public Bluetooth APIs: Classic discovery, `createBond()` for the
  system pairing dialog, and `fetchUuidsWithSdp()` for the service records the device advertises.
- **Every system Bluetooth event is logged**: adapter state, discovery, bonding, SDP results, and ACL
  connects and disconnects. An ACL disconnect often explains a lost link better than the socket
  exception does.
- **The socket** is `createRfcommSocketToServiceRecord(uuid)`, or its insecure variant, which logs a
  warning when the device is not paired. The vendor SDK's own Bluetooth support targets desktop Java APIs that do not exist on
  Android, so the transport is written on Android's standard socket API: no hidden APIs, no
  channel-number connects, and never "the first device found". Discovery is cancelled before
  connecting, because it slows RFCOMM connects down.

## The transport seam

The vendor's SDK talks to an abstract transport. I put one class between the SDK and every real
link, so each transport only has to implement four small methods:

```mermaid
classDiagram
    direction LR
    class SdkTransport["Vendor SDK transport"] {
        <<abstract>>
    }
    class LinkComm["Transport seam"] {
        <<abstract>>
        reader thread and buffer
        records what crossed the wire
        hold open or per transaction
        #openLink()
        #readChunk(buffer)
        #writeLink(bytes)
        #closeLink()
    }
    class BtComm["Bluetooth RFCOMM"]
    class UsbComm["USB serial"]
    class PipeLink["In-memory pipe (tests)"]
    class SerialLink["COM port (Windows bridge)"]
    SdkTransport <|-- LinkComm
    LinkComm <|-- BtComm
    LinkComm <|-- UsbComm
    LinkComm <|-- PipeLink
    LinkComm <|-- SerialLink
```

- **A reader thread and a buffer** turn a Bluetooth stream into what the SDK expects from a serial
  port: reads honour their timeouts, replies that arrive in pieces are reassembled before the SDK
  sees them, and a buffer flush never drops a reply that arrived after the last send.
- **It records what actually crossed the wire.** The SDK returns the same empty result whether
  nothing was sent or the link died after the request, so the seam's own record is what tells
  "nothing sent" apart from "unknown".
- **Two connection models.** By default the app holds the socket open and the SDK's
  per-transaction connect and disconnect become no-ops. "Reconnect per transaction" lets the SDK
  open and close the link every time. Nothing ever reconnects automatically: a lost link is logged
  with its reason and the operation that was running.
- **The same seam carries the tests and the bridge.** An in-memory pipe stands in for hardware in
  the tests, and the Windows bridge added a COM-port implementation without touching the core.

## What a sale tap does

```mermaid
flowchart TD
    tap["Sale tapped"] --> lock{"Unresolved<br/>payment?"}
    lock -- yes --> resolve["Open the resolve dialog"]
    lock -- no --> gate{"Terminal info succeeded<br/>on this connection?"}
    gate -- no --> why["Log why the sale<br/>cannot run"]
    gate -- yes --> confirm["Confirmation dialog<br/>with the exact amount sent"]
    confirm --> save{"In-flight record<br/>saved to disk?"}
    save -- no --> ns["Not sent:<br/>nothing written"]
    save -- yes --> send["Send through the SDK<br/>on the worker thread"]
    send --> result{"Result"}
    result -- "approved, declined<br/>or not sent" --> clear["Clear the record"]
    result -- unknown --> keep["Keep the record as UNKNOWN:<br/>payments blocked until<br/>resolved with a note"]
```

- **No button is ever greyed out.** A tap that cannot run logs the reason instead, so a tester always
  learns why. A sale tapped while a payment is unresolved opens the resolve dialog.
- **The gate resets** on disconnect, link loss, or a change of device, UUID or mode. In
  per-transaction mode there is no lasting connection, so every payment needs its own preceding info
  request.
- **One confirmation dialog at a time**, so a double tap cannot queue two payments. The dialog shows
  the exact amount that will go over the wire, and the full app enforces a maximum amount that resets
  at every launch.
- **The lock is written with `commit()`, not `apply()`**, so it is on disk before the request goes out.
  Reads come from an in-memory copy, so the screen never waits behind a disk write, and an UNKNOWN
  lock holds for the session even if the disk write itself failed.
- **No overall timeout, on purpose.** Closing the link while the customer enters a PIN would itself
  create an unknown result. The screen shows the elapsed time, and "Abort wait" is the only way out.
  It closes the link, and an abort that arrives before the SDK opens the link stops it from opening.
- **A restart mid-payment** turns the in-flight record into UNKNOWN at the next launch.

## The diagnostic console

```mermaid
flowchart LR
    layers["Every layer:<br/>Bluetooth, USB, protocol,<br/>payment, printer"] -- "card data<br/>masked first" --> dlog[("Diagnostic log<br/>5,000 entries")]
    err["System.err tee<br/>(SDK stack traces)"] --> dlog
    crash["Crash handler<br/>(every thread)"] --> dlog
    dlog --> ui["Console<br/>(up to ~10 refreshes/s)"]
    dlog --> logcat["logcat mirror<br/>(masked text only)"]
    dlog --> share["Copy and Share<br/>(filtered, capped, no files)"]
    raw["Raw frames<br/>(off by default)"] -.-> ring[("Memory only,<br/>last 500")]
```

- **Errors the SDK swallows reach the screen.** A tee replaces `System.err`: it still writes to the
  original stream, and also turns each printed stack trace into one ERROR entry tagged with the
  current connection state. A default uncaught-exception handler logs crashes on any thread.
- **Non-blocking logging.** Adding an entry takes a short lock and only schedules work. The console
  pulls new entries incrementally, at most about ten times a second, so heavy logging never rebuilds
  the whole list. Filters work by level and by component.
- **Masking happens before anything is logged.** The card number is cut to its last four digits, and
  the cardholder's name, card token and other personal fields become "present" or "absent".
- **Raw frames are opt-in and stay in memory.** When switched on, sensitive fields are overwritten,
  a frame that cannot be parsed is not stored at all, raw frames never go to logcat or into Copy and
  Share, and switching the option off drops every frame already held.

## Permissions and packaging

- **Both Bluetooth permission models.** Android 12 and later get `BLUETOOTH_SCAN` (declared
  `neverForLocation`) and `BLUETOOTH_CONNECT`. Android 11 and older get the legacy permissions and
  location, each capped with `maxSdkVersion 30`.
- **The printer SDK's manifest is trimmed.** It asks for internet, network state, advertising, coarse
  location and USB permissions this app never uses, so the manifest merger removes them
  (`tools:node="remove"`), and keeps the version caps its own copies lack (`tools:replace`). USB host
  and Bluetooth are declared as optional features.
- **No AndroidX.** usb-serial-for-android's only dependency, a compile-time annotations package, is
  excluded, and the vendor jar's bundled desktop native libraries are excluded from the APK.
- **Debug-friendly releases.** Release builds are never shrunk, so the vendor SDK's stack traces stay
  readable, and app backup is off, so the payment lock is never restored onto another device.
- **The vendor SDK stays out of git**, and a `preBuild` check names the missing file.

## Key decisions

- **Never send a payment twice.** No automatic retry and no automatic cancel. A sale is recorded on
  disk before it is sent, and if that record cannot be saved, nothing is sent.
- **Unknown blocks everything** until a person checks the terminal and records what it showed, as
  charged or not charged, with a mandatory note.
- **Prove the link before building on it**, with a fixed bring-up order, a USB control experiment and
  a stop rule that ends in a question to the vendor rather than a workaround.
- **Keep the core free of Android**, so it can be tested without hardware and reused on Windows.

## How it was tested

- **37 hardware-free tests** in a small runner of my own run the vendor's real SDK against a scripted
  fake terminal over in-memory pipes:
  - frames arriving whole, in tiny pieces, corrupted, or cut short (held, not truncated)
  - the connection test, terminal info, and per-transaction mode
  - sales: approved (lock cleared, card data masked), declined, a different approved amount, another
    transaction's ID, and a link that drops after the request (unknown, and the next sale is blocked)
  - the guards: a sale before terminal info, the maximum amount, an in-flight record at startup, a
    record that cannot be saved (nothing sent), and resolving without a note
  - the transport seam: late bytes survive a flush, timeouts and closed links read correctly, and an
    abort before opening stops the open
  - the log: masking, raw frames never exported and capped, the entry cap, and `System.err` capture
- **A git pre-commit hook** runs them on every commit.
- **A review pass** before any hardware test found double-send and misclassification gaps, which
  were fixed.
- **On an emulator (Android 14)**: the console, permissions and Bluetooth scanning, and the
  unknown-result lock across a restart, including the resolve dialog.

## Results

- The tool is built and both variants run on an emulator.
- The tests pinned down how the vendor's closed-source SDK behaves in situations its documentation
  does not cover, which later shaped the Windows bridge.
- Its core (transport seam, payment rules, logging) was reused as the core of the
  [Windows bridge](web-pos-card-terminal-bridge.md).

**Not done yet:** Bluetooth and USB against the real terminal, and the test print on a real printer.
Whether the terminal's payment app accepts a Bluetooth connection at all is exactly what the tool is
built to find out.

## What I learned

- Turning "will this even work?" into a tool that answers it safely, instead of changing the
  product first.
- Treating payment state as something that must survive crashes and restarts.
- Handling card data in logs: mask first, keep raw traffic in memory only.
- Bluetooth Classic on modern Android: discovery, pairing, service records, sockets and both
  permission models.
- Designing a seam that outlives its first use: the same transport class now serves Bluetooth, USB,
  tests and a Windows COM port.
