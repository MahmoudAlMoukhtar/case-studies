# Card terminal diagnostics app (Android)

**An Android tool for bringing up and diagnosing the link between a phone and a card terminal over
Bluetooth or USB, with a live log a support engineer can copy and share.**

| | |
| --- | --- |
| Role | Design, implementation, tests |
| When | November 2026, 6 working days (17 commits) |
| Stack | Java 17, Android SDK (minSdk 24, target 35, no AndroidX), the terminal vendor's Java SDK, usb-serial-for-android |
| Status | Built and checked on an emulator; **not yet run against the real terminal or printer** |
| Code | Private (company work) |

## The problem

The team needed to take card payments over Bluetooth from a terminal whose vendor documented a USB
connection, without knowing whether Bluetooth would work at all. Trying it inside the real product
would mix two unknowns. The question needed a small, separate tool that shows exactly what happens
on the link, and that cannot accidentally charge a card twice while doing it.

## What I built

- **Two app variants on one core.** A *full* variant with every diagnostic control (transport
  choice, raw traffic, per-transaction mode, log filters) and a *simple* variant with only connect,
  test connection, sale and test print, for someone testing in a shop.
- **Bluetooth bring-up**: device discovery, pairing, and the list of services a device advertises,
  so you can see which channel the terminal offers.
- **Two transports behind one interface**: Bluetooth serial and USB serial. The vendor's SDK runs
  unchanged on either.
- **A payment runner** for sale and void, with the same safety rules as production code (below).
- **A test print** on an external thermal printer, kept separate from the payment link.
- **A diagnostic console** that keeps the last 5,000 events, captures crashes and errors the vendor
  SDK prints and swallows, and masks card data before anything is logged: the card number is
  reduced to its last four digits and personal fields to "present, not shown".

## Key decisions

- **Never send a payment twice.** No automatic retry and no automatic cancel. A sale is recorded on
  disk before it is sent, and if that record cannot be saved, nothing is sent.
- **Unknown blocks everything.** Any result that is not clearly approved, declined or unsent
  becomes *unknown*, survives an app restart, and blocks new payments until a person checks the
  terminal and records what it showed, with a note.
- **Tell "nothing sent" apart from "unknown"** by recording what actually went over the link, so a
  failed connection is not mistaken for a possible charge.
- **Keep the core free of Android.** The logging and payment code has no Android imports, so it runs
  in plain JVM tests.
- **Public APIs only.** Bluetooth uses the standard socket APIs, with no hidden channel tricks that
  break across Android versions.

## How it was tested

- **37 hardware-free tests** run the vendor's real SDK against a scripted fake terminal over
  in-memory pipes: connection probes, terminal info, sales and voids, results that should become
  *unknown*, restarts with a sale in flight, and the masking. A git pre-commit hook runs them on
  every commit.
- **On an emulator (Android 14)**: the console, permissions and Bluetooth scanning, and the
  unknown-result lock across a restart, including the resolve dialog.

## Results

- The tool is built and both variants run on an emulator.
- The tests pinned down how the vendor's closed-source SDK behaves in situations its documentation
  does not cover, which later shaped the Windows bridge.
- Its core code (transport interface, payment rules, logging) was reused as the core of the
  [Windows bridge](web-pos-card-terminal-bridge.md).

**Not done yet:** Bluetooth and USB against the real terminal, and the test print on a real printer.

## What I learned

- Turning "will this even work?" into a tool that answers it safely, instead of changing the
  product first.
- Treating payment state as something that must survive crashes and restarts.
- Handling card data in logs: mask first, keep raw traffic in memory only.
- Bluetooth Classic on modern Android: discovery, pairing, service records and permissions.
