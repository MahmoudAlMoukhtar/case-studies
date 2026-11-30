# Case studies

Write-ups of projects whose code I can't share. Each page covers the problem, what I built, the
decisions that mattered, how it was tested, and what is still not done.

| Project | What it is | Stack |
| --- | --- | --- |
| [Web POS to card terminal bridge](web-pos-card-terminal-bridge.md) | A Windows service that lets a browser-based point of sale take card payments over USB or Bluetooth | Java 21, jpackage + WiX |
| [Card terminal diagnostics app](android-card-terminal-diagnostics.md) | An Android tool for bringing up and debugging the link to a card terminal safely | Java 17, Android |
| [Card payment plugin](capacitor-card-payment-plugin.md) | A Capacitor plugin for card payments from a hybrid Android app | Capacitor 7, TypeScript, Java |
| [Thermal printer plugin](capacitor-thermal-printer-plugin.md) | A Capacitor plugin for receipt printing on USB thermal printers | Capacitor 7, TypeScript, Java |

## How they fit together

The two plugins came first (2025 to 2026), for a cashier app built with Ionic and Capacitor. Both
were tested on the real terminal setup and worked: card payments over USB, and receipt printing.
They had no automated tests, though, and no answer for a payment whose outcome is unknown.

The diagnostics app and the bridge (November 2026) took the payment work further. Both follow the
same rules: a payment is never sent twice, an unclear outcome blocks new payments until a person
checks the terminal, and the vendor's SDK is tested against a scripted fake terminal instead of
needing hardware for every change. The bridge reuses the diagnostics app's core.

## About the code

The code belongs to my employer and stays in private repositories. These pages leave out vendor,
product and customer names, protocol details, and anything taken from the vendors' SDKs.

Each page says what was checked and where: on real hardware, on a simulator or emulator, or in
tests. Anything not yet run on the real device is listed as not done.

## Tools

I built these with Claude Code as a coding assistant. I set the requirements and the safety rules,
reviewed the changes, and ran the tests on devices and emulators.
