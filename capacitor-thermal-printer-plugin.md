# Thermal receipt printer plugin for a Capacitor app (Android)

**A Capacitor plugin that prints receipts from a hybrid Android app on a USB thermal printer: text,
item tables, images, QR codes and barcodes, with an Arabic mode.**

| | |
| --- | --- |
| Role | Design, implementation |
| When | August 2025 to July 2026, in short bursts (11 commits) |
| Stack | Capacitor 7, TypeScript, Java 17 (Android), the printer vendor's Android SDK (from a local Maven repository) |
| Status | Android prototype; iOS is a stub. No automated tests |
| Code | Private (company work) |

## The problem

The same cashier app had to print receipts on a USB thermal printer. These printers take printer
commands, not web pages, and the vendor's SDK is Android-only. Arabic adds a second problem: the
printer prints text through code pages, not Unicode, so Arabic only comes out right with the right
code page.

## What I built

- **A JavaScript API with one call per printable element**, so the app builds the receipt itself:
  - connect to the USB printer and initialise it
  - text with alignment, style and size
  - item tables (description, price, quantity, total and optional notes), with Arabic column
    headers when the language is Arabic
  - images from a file or downloaded from a URL
  - QR codes and barcodes
  - paper feed and cut
- **An invoice helper** that prints text, a QR code or a barcode over its own short-lived
  connection.
- **A language setting** that switches the printer to an Arabic code page for text and tables.
- **Progress events** for each step, and clear errors when no printer is connected or a table or
  URL is empty.
- **A browser fallback** with mock results, so the app's screens could be built without a printer.

## Key decisions

- **Find the Arabic code page by experiment.** I wrote test-only methods that print the same Arabic
  sample through every code page and encoding the printer offers, then set the chosen one in the
  text and table paths. The test methods stay out of the public API.
- **Keep the vendor's SDK out of the repository.** The build resolves it from a local Maven
  repository and stops with a message naming the missing file.
- **Keep the API close to the printer.** One call per element keeps the plugin small and leaves
  receipt layout to the app.

## Looking back

- **No automated tests**, and no contract check: the TypeScript API declares a few methods the
  Android side never implemented (listing devices, connecting by path, disconnecting). My later
  Capacitor plugin tests its TypeScript contract against both native implementations to catch this.
- **One shared connection** is held for the app's lifetime. A newer design would make connecting,
  disconnecting and reconnecting explicit.
- **A different route for printers the operating system can drive.** My later open-source plugin
  prints HTML through the system print service, so the web view handles Arabic and right-to-left
  layout instead of printer code pages.

## What I learned

- Driving a thermal printer through a vendor SDK: connections, text attributes, bitmaps, QR codes,
  barcodes, feed and cut.
- How code pages decide whether non-Latin text prints correctly, and how to find the right one
  systematically.
- Building a Capacitor plugin around a closed-source Android library.
