# Web POS to card terminal bridge (Windows)

**A local Windows service that lets a browser-based point of sale take card payments on a card
terminal over USB or Bluetooth serial.**

| | |
| --- | --- |
| Role | Design, implementation, tests, Windows installer |
| When | November 2026, 8 working days (24 commits) |
| Stack | Java 21 (JDK HTTP server, no framework), the terminal vendor's Java SDK, jpackage + WiX, Android (test simulator), plain HTML/JS |
| Status | MVP, tested end to end against a terminal simulator; **not yet run on the real terminal** |
| Code | Private (company work) |

## The problem

A point of sale that runs in a browser cannot drive a payment terminal plugged into the PC: browsers
have no dependable access to serial ports, and the terminal vendor ships its integration as a Java
SDK. The shop needed a small local program between the two. Because it moves money, it had to
satisfy three rules above everything else:

1. A payment is never sent to the terminal twice.
2. A payment whose outcome is unknown (cable pulled, app closed mid-sale) is never forgotten and
   never silently retried.
3. Nothing outside the shop's own POS page can use it.

## What I built

```mermaid
flowchart LR
    page["POS page in the browser"] -- "HTTP on 127.0.0.1<br/>bearer token, origin allowlist" --> api
    subgraph bridge["Bridge (Windows background app)"]
        api["Local HTTP API"] --> pay["Payment service"]
        pay --> journal[("Pending-payment journal")]
        pay --> link["Serial link"]
        detect["Port detector"] --> link
        tray["Tray icon"]
    end
    link -- "USB serial or Bluetooth serial (COM port)" --> terminal["Card terminal"]
```

- **Local HTTP API** for the POS page: terminal info, start a payment, follow it (long polling),
  cancel it, and resolve a payment whose outcome is unknown.
- **One serial link** that serves USB and Bluetooth alike, because Windows presents both as COM
  ports.
- **Automatic terminal detection**: it watches the list of ports and opens a port only to check
  that a terminal answers, never to take a payment, and pauses while a payment runs.
- **A Windows app people can install**: a per-user installer that needs no admin rights, starts the
  bridge at sign-in, shows a tray icon, and closes the running bridge safely before an update.

## Key decisions

- **Write down the payment before touching the terminal.** A pending record goes to disk (temp
  file, fsync, atomic replace) before the first byte of a sale. After a crash or a lost link the
  bridge knows a sale may have happened.
- **Unknown is a real state.** A sale that is not clearly unsent becomes *unknown*. It blocks new
  payments until a person checks the terminal and records what it showed. Sales are never retried
  automatically.
- **Idempotency keys.** Every payment request carries a key; repeating it can never start a second
  sale, and reusing it for a different amount is refused.
- **Lock the local API down.** It listens on loopback only, checks the `Host` header against DNS
  rebinding, accepts only allowed origins, requires a bearer token, and caps request bodies.
- **Don't build unproven links.** USB first; Bluetooth as a trial through the same COM-port code
  with no new transport; a network transport only once the vendor confirms the terminal supports
  it.

## How it was tested

- **66 hardware-free tests** run the vendor's real SDK against a scripted fake terminal over
  in-memory pipes: split and corrupted frames, refused logins, links that drop mid-sale, a busy
  terminal, aborts, a corrupted journal, the API's security checks and idempotency. A git
  pre-commit hook runs the build and all tests.
- **A terminal simulator** I wrote as an Android app (and a PC version), so the full flow could be
  rehearsed without the real terminal, over USB and over Bluetooth.

## Results

- On an Android phone running the simulator: terminal info and an approved sale over USB, and again
  over a real Bluetooth serial port.
- The whole chain worked from a real browser: POS page → bridge → Bluetooth → phone, approved sale.
- Refreshing the page in the middle of a payment picked up the same payment.
- The installer was built, installed, run and removed on a Windows PC.

**Not done yet:** a run on the real terminal, and declined and cancelled sales on the phone. One open
problem: Windows Bluetooth serial ports do not report a disconnect, so a sale over Bluetooth can hang
until it is aborted.

## What I learned

- Designing payment software around failure first: what happens when the link drops at each step.
- Making a closed-source SDK testable without hardware, by giving it a fake terminal to talk to.
- Securing a local web API against other websites (DNS rebinding, origin checks, tokens).
- Shipping a Java app as a normal Windows program with jpackage and WiX.
