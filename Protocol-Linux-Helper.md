# Linux Helper and polkit

The desktop app runs as the user. Radio work needs root or network capabilities (see [Linux Backend](Protocol-Linux-Backend)). The app therefore starts a separate privileged process, `miidrop serve`, through polkit. The helper owns the radio. It never opens the user's files: the app reads the key file and sends its text, and Miis travel as hex in both directions.

Implemented in: `miidrop serve` in the command-line crate, the app's `helper` module, and the polkit action installed with the app.

## Process layout

```mermaid
flowchart LR
    subgraph user["User session"]
        app["Desktop app"]
        lib["Library folder"]
        keys["Key file"]
    end
    subgraph root["Privileged"]
        helper["miidrop serve -i IF"]
        radio["LinuxRadio"]
    end
    app -->|"pkexec"| helper
    app -->|"JSON commands on stdin"| helper
    helper -->|"JSON events on stdout"| app
    keys -->|"read by the app, sent as text"| app
    lib -->|"record to send"| app
    app -->|"saves received Miis"| lib
    helper --- radio
```

## Starting the helper

The app builds the command line `miidrop serve -i <interface>`.

| Condition | Command run |
|---|---|
| The app runs as root | `miidrop serve -i IF` directly |
| Otherwise | `pkexec /path/to/miidrop serve -i IF` |
| `MIIDROP_HELPER` is set | That command, split like a shell would, followed by `serve -i IF` |
| `MIIDROP_BIN` is set | That binary instead of `miidrop` from `PATH` |

The helper is started the first time the user scans, joins or hosts, and kept running until the window closes or another card is chosen. When pkexec exits with 126 or 127, the password prompt was dismissed or refused, and the app says so.

## polkit

`/usr/share/polkit-1/actions/io.github.finthetechguy.Miidrop.policy` defines the action `io.github.finthetechguy.Miidrop.serve`:

| Setting | Value |
|---|---|
| Program | `/usr/bin/miidrop` (the `exec.path` annotation) |
| Active sessions | `auth_admin_keep`: administrator password, remembered for a short time |
| Inactive sessions | Not allowed |
| Any other subject | Not allowed |

## Protocol between app and helper

One JSON object per line in each direction.

```mermaid
sequenceDiagram
    participant A as App
    participant H as Helper
    A->>H: start through pkexec
    H->>A: hello (version, MAC, active_monitor)
    H->>A: state idle
    A->>H: keys (key file text)
    H->>A: keys (beacon)
    A->>H: join (host, name)
    H->>A: state searching
    H->>A: joining (host, channel)
    H->>A: connected (role, peer)
    H->>A: state connected
    H->>A: ready, state ready
    A->>H: send (record in hex)
    H->>A: sending, peer_receiving, verdict
    H->>A: incoming, received (record, info, accepted)
    A->>H: stop
    H->>A: state idle
    A->>H: quit
```

### Commands

| `cmd` | Fields | Effect |
|---|---|---|
| `keys` | `text` | Parse the key file text. The app reads the file as the user. |
| `scan` | | Scan rounds over all channels until stopped |
| `join` | `host`: MAC or null; `name` (default `miidrop`) | Scan until a Mii Maker console with room is found, join it, and run a session |
| `host` | `channel` (default 6); `name` (default `miidrop`) | Host a network, wait for a client, and run a session |
| `send` | `record`: a 92- or 96-byte record in hex | Wrap the record and send it once both sides are ready |
| `stop` | | End the current scan, search, wait or session |
| `quit` | | Exit |

While a scan runs, `join`, `host` and `keys` end the scan and run next. While searching or waiting for a client, only `stop` and `quit` are acted on. In a session, `send`, `stop` and `quit` are acted on. Other commands get an error event.

### Events

| `event` | Fields | When |
|---|---|---|
| `hello` | `version`, `mac`, `active_monitor` | At start |
| `state` | `state`: `idle`, `scanning`, `searching`, `hosting`, `connected`, `ready` | On each change |
| `error` | `message` | On a bad command or a failure |
| `keys` | `beacon` | After `keys`; whether the beacon key is present |
| `found` | `console`: `host`, `channel`, `network_id`, `nodes`, `available`, `signal`, `names` | During a scan |
| `joining` | `host`, `channel` | A console was found and is being joined |
| `hosting` | `channel`, `beacon_key` | Hosting started |
| `connected` | `role`: `client` or `host`; `peer`: the console's name | Joined, or a console joined |
| `ready` | | Both ready messages are through |
| `sending` | `name` | A Mii was queued |
| `peer_receiving` | | The console opened the connection for our Mii |
| `verdict` | `accepted` | The console's answer to our Mii |
| `incoming` | | The console started sending a Mii |
| `received` | `accepted`, `record` (hex), `info` (fields as in `miidrop info`), `error` | A Mii arrived; `record` and `info` are null and `error` set when it could not be read |
| `left` | | The console left |

The app adds its own `exit` event with the exit code and the last lines of the helper's standard error when the process ends.

### Session loop in the helper

```mermaid
flowchart TD
    start["join or host command"] --> find{"join?"}
    find -- yes --> scan["state searching: scan until a console has room"]
    find -- no --> beacon["state hosting: beacon until a client joins"]
    scan --> joined["Link::join"]
    beacon --> joined2["client joined"]
    joined --> conn["connected event, state connected"]
    joined2 --> conn
    conn --> loop{"Command waiting?"}
    loop -- send --> queue["Queue the container, sending event"]
    queue --> ev
    loop -- "stop or quit" --> leave["Linger 0.5 s, leave, state idle"]
    loop -- none --> ev["Run the session up to 50 ms, emit its events"]
    ev -- "left" --> leave
    ev --> loop
```

When the peer's Ready arrives, the helper answers with its own. Received Miis are checked by the helper before it tells the console the verdict; the app then shows them and saves only the ones the user chooses, as the user, into the library folder.
