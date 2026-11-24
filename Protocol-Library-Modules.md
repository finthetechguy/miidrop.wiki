# Library Modules

The `miidrop` crate implements the protocol in layers that match the [Protocol Overview](Protocol-Overview). The protocol code is platform-neutral. It never runs system commands or opens network interfaces. It reaches the air only through the `Radio` trait (see [Radio Interface](Protocol-Library-Radio)). The one exception in the crate is `radio::linux`, the Linux implementation of that trait. It is compiled only on Linux, no other module depends on it, and it is covered separately on [Linux Backend](Protocol-Linux-Backend).

The same crate is used by the command-line tool, the Python bindings and, through them, the desktop app.

## Module map

```mermaid
flowchart TB
    session["session: ready, container, verdict"] --> prnn["prnn: segments, sender, receiver"]
    session --> transport["Transport trait"]
    transport --> link["link: join as a client"]
    transport --> host["host: host one client"]
    session --> container["container: CFPB"]
    container --> mii["mii: record and wrap"]
    scan["scan: find waiting consoles"] --> beacon
    link --> beacon["uds::beacon: network info, node list"]
    host --> beacon
    link --> eapol["uds::eapol: join request and reply"]
    host --> eapol
    link --> sd["uds::securedata: LLC and UDS header"]
    host --> sd
    link --> ukey["uds::key: session key"]
    host --> ukey
    eapol --> node["uds::node"]
    beacon --> node
    link --> ccmp["wifi::ccmp"]
    host --> ccmp
    link --> radio["radio: Radio trait"]
    host --> radio
    scan --> radio
    beacon --> frame["wifi::frame"]
    ccmp --> frame
    radio --> radiotap["wifi::radiotap types"]
    ukey --> keys["keys"]
    mii --> keys
```

## Modules

| Module | Role | Protocol page |
|---|---|---|
| `wifi::frame` | 802.11 MAC header, information elements, authentication, association and deauthentication frames | [802.11 Frames and CCMP](Protocol-Frames-and-CCMP), [Link Setup](Protocol-Link-Setup) |
| `wifi::ccmp` | CCMP encrypt and decrypt for three-address data frames | [802.11 Frames and CCMP](Protocol-Frames-and-CCMP) |
| `wifi::radiotap` | Radiotap parse on receive, build on send | [802.11 Frames and CCMP](Protocol-Frames-and-CCMP) |
| `wifi` | Channel and frequency conversion | [Discovery](Protocol-Discovery) |
| `uds` | Application parameters (`MII_MAKER`), node constants | [Keys](Protocol-Keys) |
| `uds::beacon` | Parse and build beacons, network info, encrypted node list | [Discovery](Protocol-Discovery) |
| `uds::node` | Node info and node tables | [Link Setup](Protocol-Link-Setup) |
| `uds::eapol` | Join request and reply | [Link Setup](Protocol-Link-Setup) |
| `uds::key` | Session key derivation | [Link Setup](Protocol-Link-Setup) |
| `uds::securedata` | LLC/SNAP and the UDS data header | [UDS Data](Protocol-UDS-Data) |
| `link` | Join a network as a client; keepalives; node list | [Link Setup](Protocol-Link-Setup), [UDS Data](Protocol-UDS-Data) |
| `host` | Host a network for one client; beacons | [Link Setup](Protocol-Link-Setup), [Discovery](Protocol-Discovery) |
| `prnn` | PRNN segments, the sending and receiving side of a connection | [PRNN Transport](Protocol-PRNN-Transport) |
| `session` | The exchange: control messages, containers, verdicts | [Exchange Flow](Protocol-Exchange-Flow) |
| `container` | Build and read the 512-byte container | [Containers](Protocol-Containers) |
| `mii` | Mii record fields, validation, CRC, AES-CCM wrap | [Mii Records](Protocol-Mii-Records) |
| `keys` | Key file parsing, key scrambler | [Keys](Protocol-Keys) |
| `scan` | Listens on each channel and reports Mii Maker hosts | [Discovery](Protocol-Discovery) |
| `radio` | The `Radio` trait and `Received` frame | [Radio Interface](Protocol-Library-Radio) |
| `radio::pcap` | Reads classic pcap files | [Radio Interface](Protocol-Library-Radio) |
| `radio::linux` | Linux backend, built only on Linux | [Linux Backend](Protocol-Linux-Backend) |
| `sim` | Simulated console, tests only | [Simulated Console](Protocol-Library-Simulation) |

## Design points

### Blocking links, sans-IO transport

`link::Link` and `host::HostLink` own the radio. They do blocking receives with timeouts and send keepalives or beacons while they wait. `prnn::Sender` and `prnn::Receiver` do no I/O: the caller passes in each segment and the time in milliseconds, and polls the sender for the next segment that is due. `session::Session` drives them over a link.

### The Transport trait

`session` does not care which side of the network it is on. It talks to a `Transport`:

| Method | Does |
|---|---|
| `node_id()` | This node's ID: 1 when hosting, 2 when joined |
| `send(channel, dst, payload)` | Sends one UDS data packet |
| `recv(timeout)` | Waits for the next `LinkEvent` |
| `close()` | Leaves or ends the network |

`Link` and `HostLink` both implement it, so the same `Session` code sends and receives Miis whether miidrop joined or hosts.

```mermaid
flowchart LR
    caller["CLI or helper"] -->|"send_mii, receive_mii, next_event"| session["Session"]
    session -->|"send(channel, dst, payload)"| t["Transport"]
    t -->|"LinkEvent: Packet, Nodes, Left"| session
    t --- link["Link (client)"]
    t --- host["HostLink (host)"]
    link --> radio["Radio"]
    host --> radio
```

### Events

`Link` and `HostLink` report `LinkEvent`s: a `Packet`, a new node list (`Nodes`), or `Left`. `Session` turns those into exchange events: `PeerReady`, `Ready`, `PeerReceiving`, `Verdict`, `Incoming`, `Received`, `Nodes`, `Failed` with a reason, and `Left`.

`Session` also offers blocking calls built on these events: `wait_ready`, `send_mii`, `send_raw`, `receive_mii`, `flush` and `linger`. A cancel flag makes them stop with `Cancelled`.

### Errors

The library has one error type with these kinds: key file, format, authentication, I/O, timeout, session, and cancelled.

## Python module

The `miidrop` Python module, built from `crates/miidrop-py` with maturin, exposes the parts the desktop app needs. Radio work stays in the helper process (see [Linux Helper and polkit](Protocol-Linux-Helper)).

| Name | What it is |
|---|---|
| `Record(data)` | A Mii from a 96-byte record or a 92-byte stored one. `bytes(record)` gives the 96 bytes. |
| `Record.name`, `creator`, `mii_id`, `birthday`, `system_id`, `creator_mac` | Fields of the record |
| `Record.crc_valid`, `favourite`, `copying_allowed`, `sharing_disabled` | Flags |
| `Record.issues()` | Every reason a console would refuse it, as text |
| `Record.field(name)`, `Record.fields()` | One appearance field, or all of them as a dict |
| `read(data, keys=None)` | A `Record` from any supported form. Wrapped records and containers need the key file's text. |
| `check_keys(text)` | Checks the key file's text; returns whether it has the beacon key |
| `RECORD_SIZE` | 96 |
