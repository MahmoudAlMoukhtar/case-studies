# Web POS to card terminal bridge (Windows)

**A local Windows service that lets a browser-based point of sale take card payments on a card
terminal over USB or Bluetooth serial.**

| | |
| --- | --- |
| Role | Design, implementation, tests, Windows installer |
| When | November 2026, 8 working days (24 commits) |
| Stack | Java 21 (JDK HTTP server, no framework), the terminal vendor's Java SDK, jpackage + jlink + WiX 3, Android (test simulator), plain HTML/JS |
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

## Architecture

```mermaid
flowchart LR
    page["POS page in the browser"] -- "HTTP on 127.0.0.1<br/>bearer token, origin allowlist" --> api
    subgraph bridge["Bridge (Windows background app)"]
        api["Local HTTP API<br/>(JDK HTTP server)"] --> pay["Payment service<br/>(idempotency, status)"]
        pay --> runner["Payment runner<br/>(one worker thread)"]
        runner --> journal[("Pending-payment journal")]
        runner --> sdk["Vendor SDK<br/>(closed source)"]
        sdk --> link["Serial link<br/>(transport adapter)"]
        detect["Terminal detector"] --> scan["Port scanner<br/>(Windows registry)"]
        detect --> pay
        tray["Tray icon and lifecycle"]
    end
    link -- "USB serial or Bluetooth SPP<br/>(both appear as COM ports)" --> terminal["Card terminal"]
```

- **The payment core is shared with the [diagnostics app](android-card-terminal-diagnostics.md).**
  It has no Android imports, so the same runners, result classification and log masking run on
  Windows unchanged.
- **One seam to the hardware.** The vendor's SDK talks through a transport adapter. The serial link
  implements it for any COM port, and a future network transport would be one new class.
- **One operation at a time.** Every terminal operation runs on a single worker thread, and a second
  one is refused while the first runs.

## The local API

| Endpoint | What it does |
| --- | --- |
| `GET /v1/health` | State (`idle`, `busy`, `reconciliation_required`), any pending payment, and what terminal detection found. No token needed |
| `GET /v1/terminal` | Asks the terminal for its information now |
| `GET /v1/terminal/vendor-check` | The same question through the vendor's own serial code, bypassing mine, to tell my transport's faults from the terminal's |
| `GET /v1/ports`, `POST /v1/config/terminal` | Lists COM ports by kind (USB, Bluetooth, other) and chooses one |
| `POST /v1/payments` | Starts a payment. Needs an `Idempotency-Key` header, and the amount is a string |
| `GET /v1/payments/{id}?wait=20` | Long-polls for the result, up to 30 seconds per request |
| `POST /v1/payments/{id}/cancel` | Stops waiting by closing the link. It is not a cancel on the terminal |
| `GET /v1/pending`, `POST /v1/pending/resolve` | The unresolved payment, and clearing it with what the terminal showed and a note |

A payment ends as `approved`, `declined`, `failed_not_sent` or `unknown`. Errors share one shape,
`{"error": {"code": "...", "message": "..."}}`, with codes the page can act on, such as
`terminal_busy`, `reconciliation_required`, `idempotency_conflict` and `bridge_closing`.

- **Amounts travel as strings** and become integer minor units at the edge, so no floating-point
  value ever reaches the terminal.
- **Idempotency.** A key is 8 to 100 characters, and the bridge remembers which amount and
  currency it was used for. The same key again returns the same payment (`200` instead of `201`),
  and the same key with a different amount is refused (`409`). The test page saves its key before
  the request goes out and reuses it after a reload, so a refresh mid-payment picks up the same
  payment instead of starting a second one.
- **Only safe fields leave the bridge.** The page gets an allowlist of reply fields. The card number
  arrives masked, and the cardholder's name, tokens and raw card data never leave the bridge.
- **Long polling** waits on the payment object itself, so the result reaches the page the moment it
  is known, without a polling loop on the server.

## Locking the API down

Any website the cashier visits can try to call a server on `127.0.0.1`. Every request passes four
gates before it can reach the terminal:

```mermaid
flowchart LR
    req["Request"] --> g1{"Arrived on<br/>127.0.0.1?"}
    g1 -- no --> x1["Cannot connect:<br/>loopback only"]
    g1 -- yes --> g2{"Host header is<br/>127.0.0.1 or localhost?"}
    g2 -- no --> x2["403 bad_host"]
    g2 -- yes --> g3{"Origin absent<br/>or allowlisted?"}
    g3 -- no --> x3["403 origin_not_allowed"]
    g3 -- yes --> g4{"Bearer token<br/>matches?"}
    g4 -- no --> x4["401 unauthorized"]
    g4 -- yes --> ok["Handler<br/>(body capped at 4 KB)"]
```

1. **Loopback only.** The socket is bound to `127.0.0.1`, so nothing off the PC can connect.
2. **Host check.** It stops DNS rebinding: a hostile domain that resolves to `127.0.0.1` still sends
   its own name in the `Host` header.
3. **Origin allowlist.** CORS headers go only to listed origins, with `Vary: Origin`.
4. **Bearer token.** It is compared in constant time. Because `Authorization` is not a
   CORS-safelisted header, browsers must send a preflight first, so another site cannot fire a
   "simple request" that starts a payment.

The bridge can also serve the test page itself. It fills in the token as the page leaves the
bridge, and sends it with `X-Frame-Options: DENY`, `frame-ancestors 'none'`, `no-store` and no CORS
header, so no other site can frame it or read it. The terminal setting accepts only a COM port name
or the local simulator, so the bridge cannot be pointed at a device on the network.

## A payment, step by step

```mermaid
sequenceDiagram
    autonumber
    participant Page as POS page
    participant API as Bridge API
    participant R as Payment runner
    participant J as Journal (disk)
    participant T as Terminal
    Page->>API: POST /v1/payments (Idempotency-Key, amount)
    API->>R: start: info request, then sale
    API-->>Page: 201 with paymentId, status in_progress
    Page->>API: GET /v1/payments/{id}?wait=20
    R->>T: info request
    T-->>R: terminal info
    Note over R,T: No info answer means no sale: failed_not_sent
    R->>J: write the in-flight record (temp file, fsync, atomic rename)
    Note over R,J: If the record cannot be written, nothing is sent
    R->>T: sale
    T-->>R: reply
    R->>R: classify the reply
    alt approved, declined or not sent
        R->>J: delete the record
    else unknown
        R->>J: mark the record UNKNOWN
    end
    API-->>Page: final status
```

## The unknown state

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> busy: payment starts
    busy --> idle: approved, declined or not sent
    busy --> reconciliation_required: outcome unknown
    [*] --> reconciliation_required: in-flight record found at startup
    reconciliation_required --> idle: a person checks the terminal and resolves it with a note
```

- **The journal is one small file** with only what a person needs to find the transaction on the
  terminal: operation, amount, local transaction ID, time, port, state and reason. It holds no card
  data and no protocol frames.
- **Crash-safe writes.** Each save writes a temp file, forces it to the disk and atomically replaces
  the real file, so a crash leaves the old record or the new one, never half of either.
- **Every failure lands on the blocked side.** An in-flight record found at startup means the bridge
  stopped mid-payment, so it becomes UNKNOWN. An unreadable or corrupt record also reads as UNKNOWN,
  not as empty, and a record that cannot be deleted keeps blocking.
- **One process per journal.** An operating-system file lock, which the OS releases however the
  process ends, stops a second copy from clearing the lock of a payment still running. Testing found
  exactly that bug in the command-line tool.

## Classifying a reply

The vendor's SDK returns the same empty result whether nothing was sent or the link died after the
request went out. So the transport adapter records what actually crossed the wire. A flag is set
before the first byte of the request is written, so even a write that fails half way counts as
"sent". The classifier then works through the reply:

```mermaid
flowchart TD
    resp{"Reply?"} -- none --> sent{"Any byte<br/>sent?"}
    sent -- no --> ns["failed_not_sent<br/>(safe to retry by hand)"]
    sent -- yes --> unk["unknown"]
    resp -- yes --> id{"Other<br/>tx ID?"}
    id -- yes --> unk
    id -- no --> st{"Status<br/>field?"}
    st -- no --> unk
    st -- yes --> term{"Terminal<br/>error?"}
    term -- yes --> contra{"Host says<br/>approved?"}
    contra -- yes --> unk
    contra -- no --> dec["declined"]
    term -- no --> host{"Host<br/>code?"}
    host -- "missing, or a partial or<br/>conditional approval" --> unk
    host -- "a decline code" --> dec
    host -- "00" --> amt{"Amount<br/>matches?"}
    amt -- no --> unk
    amt -- yes --> ok["approved"]
```

The classifier is deliberately conservative. Blocking a cashier needlessly is acceptable; telling
them a card was declined when it was charged is not. That is why contradictory replies, ISO 8583
partial or conditional approvals, and approvals for the wrong amount all count as unknown.

## Finding the terminal

Nobody has to pick a port. The detector watches the system and opens a port only to check it: once
at start, when a USB or outgoing Bluetooth port appears, and when the port in use stops answering.

```mermaid
flowchart TD
    poll["Every few seconds: read the COM port list<br/>(opens nothing)"] --> change{"Worth a<br/>check?"}
    change -- no --> poll
    change -- yes --> busy{"Payment running<br/>or unresolved?"}
    busy -- yes --> poll
    busy -- no --> check["Check the port: a short handshake, then<br/>an info request with a deadline (USB first)"]
    check --> ans{"Answer"}
    ans -- "accepted by the SDK,<br/>with a terminal ID" --> use["Use this port<br/>and remember it"]
    ans -- "something else" --> leave["Leave the device alone<br/>until it is unplugged"]
    ans -- "silence or busy" --> back["Try again later:<br/>30 s, 1, 2, then every 5 minutes"]
```

- **The port list comes from the Windows registry**, so watching it costs nothing and an unplugged
  terminal shows at once. Each port is classified as USB, Bluetooth or other from its device path and
  description. Bluetooth ports are named after the paired device, and USB ports carry their vendor
  and product IDs.
- **Detection never sends a payment** and never runs while a payment runs or is unresolved. A payment
  that arrives during a check waits for it, with a limit, and detection starts no new check while a
  payment waits. The coordination is a handful of synchronized methods with `wait`/`notify`.

## Installing and running on Windows

- **One installer, no admin rights, no Java needed.** `jpackage` builds the program with a
  jlink-trimmed runtime (only the modules it uses, debug info stripped, compressed). A second
  `jpackage` pass wraps it in a WiX 3 per-user installer of about 38 MB.
- **A normal background app.** It starts at sign-in, has desktop and Start menu shortcuts, runs
  without a console window, and shows a tray icon. The icon's menu shows the bridge and terminal
  state, and opens the payment page, copies the pairing code, opens the log folder or exits.
  Starting it again while it runs just opens the page.
- **Safe exit.** Exit during a payment refuses new work and closes once the payment ends. The HTTP
  server stops with a grace period, so a waiting long poll still gets its answer.
- **Safe upgrades.** A custom installer action closes the running bridge before any file is
  replaced. If a payment is running, it asks the cashier to finish it and press Retry.
- **Uninstalling keeps the journal**, the pairing token and the chosen port, so an unresolved payment
  survives a reinstall.

## Key decisions

- **Write down the payment before touching the terminal**, and treat *unknown* as a real state that
  only a person can clear.
- **Make retries harmless** with idempotency keys on the server and a saved key in the page.
- **Defend the local API like a public one**, because every website the cashier opens can reach
  `127.0.0.1`.
- **Don't build unproven links.** USB first; Bluetooth as a trial through the same COM-port code with
  no new transport; a network transport only once the vendor confirms the terminal supports it. Each
  trial was run as a scripted spike with a written stop rule, such as "no COM port appears: stop and
  ask the vendor".

## How it was tested

```mermaid
flowchart TB
    subgraph unit["Hardware-free tests, on every commit"]
        direction LR
        tests["66 tests"] --> sdk1["Vendor SDK<br/>(the real one)"] --> pipe["In-memory pipes"] --> fake["Scripted fake terminal"]
    end
    subgraph rehearsal["Rehearsal on a phone"]
        direction LR
        browser["Browser and test page"] --> br["Bridge"] --> bt["Bluetooth SPP<br/>(real COM port)"] --> phone["Android phone<br/>running the simulator"]
    end
    unit ~~~ rehearsal
```

- **66 hardware-free tests** in a small runner of my own run the vendor's real SDK against a
  scripted fake terminal:
  - frames arriving whole or in tiny pieces, and a corrupted frame that must be rejected and
    reported
  - a refused connection (nothing sent), a link that drops after the request, aborts, and a second
    operation while one runs
  - the journal: round trips, a corrupt record that must still block, and an in-flight record at
    startup that blocks the next sale until it is resolved
  - the API: a sale sent exactly once, the four security gates, declines, and abort leading to
    unknown
  - detection: finding the terminal first, leaving other devices alone, following the terminal out
    and back in, and giving up on silent devices
  - the registry parsers for port kinds, Bluetooth names and USB IDs
- **A git pre-commit hook** runs the build and every test on each commit.
- **A terminal simulator** I wrote as an Android app (and a PC version), so the whole flow could be
  rehearsed without the real terminal, plus a test web page that logs every request it makes.

## Results

- On a real Android phone running the simulator: terminal info and an approved sale over the USB
  cable (through adb port forwarding), then over a real Bluetooth serial port using the same serial
  link code that will talk to the real terminal.
- The whole chain worked from a real browser: POS page → bridge → Bluetooth → phone, approved sale.
- Refreshing the page in the middle of a payment picked up the same payment.
- The installer was built, installed, run and removed on a Windows PC.

**What the phone run found:**

- **Windows Bluetooth serial ports do not report a disconnect.** Turning Bluetooth off on the phone
  mid-sale left the sale waiting with no result. The bridge has to detect the drop itself, or let the
  cashier stop waiting. Still open.
- **A second copy of the tool could clear a running payment's lock.** Fixed with the per-journal file
  lock above.
- **A silent terminal can hold the info step for over a minute** while the vendor's library retries.
  A shorter deadline for that step is safe, because nothing financial has been sent yet. Planned.

**Not done yet:** a run on the real terminal; declined and cancelled sales on the phone (they are
covered by the hardware-free tests); Chrome's Local Network Access prompt, which only appears for a
page on a public HTTPS origin calling `127.0.0.1` and so needs the real staging site; code signing
and an updater.

## What I learned

- Designing payment software around failure first: what happens when the link drops at each step.
- Making a closed-source SDK testable without hardware, by giving it a fake terminal to talk to and
  recording what crosses the wire.
- Securing a local web API against other websites: DNS rebinding, origin checks, preflight-forcing
  tokens, and frame protection.
- Shipping a Java app as a normal Windows program with jpackage, jlink and WiX.
