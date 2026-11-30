# Card payment plugin for a Capacitor app (Android)

**A Capacitor plugin that lets a hybrid Android app take card payments and refunds on a card
terminal, either through the terminal vendor's payment app or directly over USB serial.**

| | |
| --- | --- |
| Role | Design, implementation |
| When | April 2025 to May 2026, in short bursts (11 commits) |
| Stack | Capacitor 7, TypeScript, Java 17 (Android), the terminal vendor's Java SDK, usb-serial-for-android, Gson |
| Status | Android only (iOS is a stub). The USB route is used by an Android cashier app. No automated tests |
| Code | Private (company work) |

## The problem

A cashier app built with web technology (Ionic and Capacitor) had to take card payments on a
terminal. The web layer cannot reach USB devices or start other apps, and the terminal vendor
ships its integration as a Java library plus a payment app of its own. The app needed a native
bridge with a small JavaScript API.

## What I built

- **One JavaScript API, two ways to reach the terminal:**
  - **Through the vendor's payment app.** The plugin opens the app with the sale details and waits
    for its answer. If the app is not installed, the call fails with a clear message.
  - **Directly over USB serial.** The plugin finds the terminal's USB serial port, asks Android
    for USB permission when needed, and runs the vendor's SDK over that port: a terminal info
    request, then a sale or a refund.
- **A result check before anything counts as approved.** The reply must say approved, the
  approved amount must match the amount requested, and the authorisation code and reference number
  must be present. Anything else is reported as declined, with the terminal's reply attached for
  support.
- **Progress events** for the USB route (opening the port, asking the terminal, sending the sale),
  so the app can show where a payment is.
- **A browser fallback.** In a web browser the payment-app method returns a mock approval and the
  USB methods report "not supported", so the app's screens could be built without a terminal.

## Key decisions

- **Check the amount, not only the response code.** A reply that says approved for a different
  amount is treated as declined.
- **Keep experiments out of the public API.** While bringing up the USB link I tried four variants
  of the connection and send sequence. Once the flow was settled, the variants moved into
  test-only code marked as never for production, so the app can only call the settled method.
- **Keep the vendor's SDK out of the repository.** It is confidential, so it stays out of git, and
  the build stops with a message naming the missing file instead of failing somewhere obscure.

## Results

- Its USB route, used from an Android cashier app, is the only setup in this body of work that has
  run against the real terminal so far.
- Its serial setup became the reference for the later
  [diagnostics app](android-card-terminal-diagnostics.md) and
  [Windows bridge](web-pos-card-terminal-bridge.md).

## Looking back

This was my first payment integration, and the later projects fixed what it lacked:

- **No automated tests.** It was checked by hand in the app. The diagnostics app and the bridge run
  the vendor's SDK against a scripted fake terminal (37 and 66 tests), and this plugin would need
  the same before further changes.
- **No "unknown" outcome.** A payment here ends approved or declined. The later projects add an
  *unknown* state for a sale whose outcome cannot be known, which blocks new payments until a
  person checks the terminal.
- **The TypeScript API and the native code drifted apart.** Some options declared in TypeScript
  are not read on the Android side. My later Capacitor plugin checks its TypeScript contract
  against both native implementations in its tests for this reason.

## What I learned

- Writing a Capacitor plugin: the JavaScript contract, the Android side, events and a web fallback.
- USB serial on Android: finding the device, permissions, and running a vendor SDK over it.
- Calling another Android app for a result, and checking that result instead of trusting it.
