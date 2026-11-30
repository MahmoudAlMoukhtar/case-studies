# Thermal receipt printer plugin for a Capacitor app (Android)

**A Capacitor plugin that prints receipts from a hybrid Android app on a USB thermal printer: text,
item tables, images, QR codes and barcodes, with an Arabic mode.**

| | |
| --- | --- |
| Role | Design, implementation |
| When | August 2025 to July 2026, in short bursts (11 commits) |
| Stack | Capacitor 7, TypeScript, Java 17 (Android), the printer vendor's Android SDK (from a local Maven repository) |
| Status | **Tested on the real terminal setup: printing succeeded.** Android only (iOS is a stub). No automated tests |
| Code | Private (company work) |

## The problem

The same cashier app had to print receipts on a USB thermal printer. These printers take printer
commands, not web pages, and the vendor's SDK is Android-only. Arabic adds a second problem: the
printer prints text through code pages, not Unicode, so Arabic only comes out right with the right
code page.

## Architecture

```mermaid
flowchart LR
    subgraph app["Cashier app (Ionic, Angular)"]
        ui["Receipt code"]
    end
    subgraph plugin["Printer plugin"]
        ts["TypeScript API<br/>and web fallback"]
        java["Android plugin class"]
        shared["Shared connection<br/>and printer object"]
        temp["Invoice helper<br/>(own short-lived connection)"]
    end
    subgraph sdk["Vendor printer SDK (AAR)"]
        cmd["Printer command builder"]
        usb["USB connection"]
    end
    printer["USB thermal printer"]

    ui -- "printText, printTable, printQRCode, ..." --> ts
    ts -- "Capacitor bridge" --> java
    java --> shared
    java --> temp
    shared --> cmd
    temp --> cmd
    cmd --> usb
    usb -- "USB" --> printer
    java -. "usbPrintProgress events" .-> ui
```

One call to `initializePrinterUsb()` opens the connection and creates a printer object that every
later call reuses. The app then builds the receipt one element at a time.

## API at a glance

| Call | What it does |
| --- | --- |
| `initializePrinterUsb()` | Finds the first USB printer, connects, and clears the printer's buffer |
| `setCurrentLang({ lang })` | Switches text and tables to the Arabic code page when `lang` is `ar` |
| `printText({ text, alignment?, attribute?, textSize? })` | Text with alignment, font style and size |
| `printTable({ items, lang })` | An item table, then feeds and cuts |
| `printBitmap({ path, ... })` / `printImageFromUrl({ imageUrl, ... })` | An image from a file or downloaded from a URL |
| `printQRCode({ text, ... })` / `printBarCode({ text, symbology?, ... })` | QR code or barcode (Code 128 by default) |
| `feedLine({ lines? })` / `cutPaper({ mode? })` | Paper feed and cut |
| `printInvoiceUsb({ type, text })` | Prints text, a QR code or a barcode over its own connection |
| `usbPrintProgress` event | `{ stage, message }` for each step |

The text, image, code, feed and cut calls check that a printer is connected and reject with a clear
message if not. Empty tables and empty URLs are rejected too.

## Connecting

The vendor's SDK connects asynchronously and reports the outcome through a listener. The plugin
keeps the JavaScript promise open until that callback arrives, then resolves or rejects it from
there:

```mermaid
sequenceDiagram
    autonumber
    participant App as Cashier app (JS)
    participant P as Plugin (Android)
    participant SDK as Printer SDK
    participant Pr as Thermal printer
    App->>P: initializePrinterUsb()
    P->>SDK: list USB printers, take the first
    P->>SDK: connect(path, listener)
    Note over App,P: The promise stays open
    SDK->>Pr: open the USB device
    SDK-->>P: status callback
    alt connected
        P->>SDK: create the printer object, initialise it
        P-->>App: resolve { success: true }
    else failed or interrupted
        P-->>App: reject with the SDK's message
    end
```

## Composing a receipt

Receipt layout stays in the app. A typical Arabic receipt from the web layer:

```ts
// The plugin object, registered with Capacitor (name changed for this page).
await printer.initializePrinterUsb();
await printer.setCurrentLang({ lang: 'ar' });

await printer.printImageFromUrl({ imageUrl: logoUrl, width: 200 });
await printer.printText({ text: 'إيصال بيع\n' });
await printer.printQRCode({ text: receiptUrl });

// The table ends the receipt: it prints the rows, feeds two lines and cuts.
await printer.printTable({
  lang: 'ar',
  items: [
    { item: 'قهوة', price: 12, quantity: 2, total: 24 },
    { item: 'كعك', price: 9.5, quantity: 1, total: 9.5, notes: 'بدون سكر' },
  ],
});
```

## Item tables

- **Four fixed-width columns** of 18, 8, 8 and 8 characters (42 per line): description on the left,
  price, quantity and total aligned right.
- **Number formatting on the native side:** prices and totals with two decimals, quantities as
  whole numbers, so every receipt lines up the same way.
- **Notes** print on their own line under the item they belong to.
- **Headers follow the language:** Arabic headers and the Arabic code page when `lang` is `ar`,
  English otherwise.

## Arabic: code pages and charsets

A thermal printer does not understand Unicode. Two settings have to agree before an Arabic letter
comes out right:

```mermaid
flowchart LR
    s["Text in the app<br/>(Unicode)"] -- "charset: the SDK<br/>encodes it on the phone" --> b["Bytes"]
    b -- "USB" --> cp["The printer's active<br/>code page"]
    cp -- "glyph table<br/>in the printer" --> g["Printed letters"]
```

If either side is wrong, the receipt prints question marks or the wrong letters. Rather than guess,
I wrote diagnostic methods that walk both sides:

- one prints a labelled Arabic sample under each candidate code page in turn,
- another prints the same sample encoded with each candidate charset.

A single strip of paper then shows which combination prints readable Arabic. The text and table
calls select that code page when the language is Arabic. The diagnostic code was removed
afterwards; only its declarations remain, in a test-only file outside the public API.

## Images

`printImageFromUrl` downloads the image with `HttpURLConnection`, decodes it with `BitmapFactory`
and hands the bitmap to the SDK, which prints it as a raster image at the requested width (200 by
default). `printBitmap` does the same for an image file already on the device.

## Build: a vendor AAR inside a library

The Android Gradle Plugin refuses a direct local `.aar` dependency in a library module, because
the library it produces would not contain the vendor's classes. The build therefore:

1. publishes the vendor AAR into a Maven repository inside the project with `maven-publish`,
2. depends on it by its Maven coordinates like any other library,
3. checks in `preBuild` that the AAR is there, and stops with a message naming the missing file if
   it is not. The AAR is confidential and stays out of git.

## Key decisions

- **Find the Arabic code page by experiment**, on paper, instead of trusting the documentation.
- **Keep the API close to the printer.** One call per element keeps the plugin small and leaves
  receipt layout to the app.
- **Keep the vendor's SDK out of the repository**, with a build check that says what is missing.

## Results

- **Tested on the real terminal setup, and it worked.** The cashier app printed receipts through
  this plugin on the real hardware.
- It worked alongside the [card payment plugin](capacitor-card-payment-plugin.md), which took
  payments on the same terminal setup.

## Looking back

- **No automated tests** (it was tested by hand on the real hardware), and no contract check: the
  TypeScript API declares a few methods the Android side never implemented (listing devices,
  connecting by path, disconnecting). My later Capacitor plugin tests its TypeScript contract
  against both native implementations to catch this.
- **The table call cuts the paper.** That ties a layout decision to the plugin: nothing can follow a
  table on the same receipt. Feed and cut belong to the app.
- **One shared connection** is held in a static field for the app's lifetime. A newer design would
  make connecting, disconnecting and reconnecting explicit.
- **Image downloads run on the plugin thread without timeouts.** Capacitor runs plugin methods on
  one shared background thread, so a slow server holds up every other plugin call. The download
  needs its own thread and connect and read timeouts.
- **A different route for printers the operating system can drive.** My later open-source plugin
  prints HTML through the system print service, so the web view handles Arabic and right-to-left
  layout instead of printer code pages.

## What I learned

- Driving a thermal printer through a vendor SDK: connections, text attributes, bitmaps, QR codes,
  barcodes, feed and cut.
- How charsets and code pages decide whether non-Latin text prints correctly, and how to find the
  right pair systematically.
- Packaging a closed-source Android library inside a Capacitor plugin.
