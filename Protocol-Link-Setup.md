# Link Setup

After [Discovery](Protocol-Discovery), the client joins the host's network in three steps: 802.11 open authentication, association, and an EAPoL join request that admits it as a node. Both sides derive the session key from the network and the host's MAC, and the join request and everything after it travel in CCMP data frames (see [802.11 Frames and CCMP](Protocol-Frames-and-CCMP)).

Implemented in: `wifi::frame`, `uds::key`, `uds::eapol`, `uds::node`, `link`, `host`.

## Roles

miidrop can take either side. It names them by what miidrop does:

| miidrop does | The console does | Mii Maker on the console |
|---|---|---|
| **Join** (client): listens for beacons, authenticates, associates, asks to join, sends keepalives. | Hosts the network and sends beacons. | **Wait for Players** |
| **Host**: sends beacons, answers authentication and association, admits one client. | Joins the network. | **Search for Players** |

The host's node ID is 1. The client's node ID is 2.

## Handshake

```mermaid
sequenceDiagram
    participant C as Client
    participant H as Host
    H-->>C: Beacons
    C->>H: Authentication, transaction 1
    H->>C: Authentication, transaction 2, status 0
    C->>H: Association request, SSID = network ID
    H->>C: Association response, status 0, AID
    Note over C,H: key = session_key(slot 0x2D key, network ID, host MAC)
    C->>H: EAPoL join request (CCMP): AID and node info
    H-->>C: Node list (CCMP, broadcast)
    H->>C: EAPoL join reply (CCMP): node ID and node table
    C->>H: Keepalives every 1.1 s
```

### Authentication

Open system authentication, management subtype 11.

| Field | Client to host | Host to client |
|---|---|---|
| Address 1 | Host MAC | Client MAC |
| Address 2 | Client MAC | Host MAC |
| Address 3 | Host MAC | Host MAC |
| Body | Algorithm 0, transaction 1, status 0 | Algorithm 0, transaction 2, status 0 |

### Association request

Management subtype 0, from client to host.

| Offset in body | Size | Field | Value |
|---|---|---|---|
| 0 | 2 | Capability | `0x0431` |
| 2 | 2 | Listen interval | 1 |

Elements:

| ID | Element | Contents |
|---|---|---|
| 0 | SSID | The network ID as 8 upper-case hex digits, for example `BF3BFA3E` |
| 1 | Rates | `02 04 0b 0c 12` followed by the host's rates, first 8 bytes |
| 50 | Extended rates | The rest of those rates, if any |

### Association response

Management subtype 1, from host to client.

| Offset in body | Size | Field | Value |
|---|---|---|---|
| 0 | 2 | Capability | `0x0431` |
| 2 | 2 | Status | 0 for success |
| 4 | 2 | Association ID | AID with the top two bits set (`aid | 0xc000`) |

Elements: SSID (the network ID as above), rates `96 98 a4 b0 c8 e0 ec`, DS parameter with the channel, ERP `00`. miidrop always gives AID 1.

### Join request and reply

Both are EAPoL frames: the CCMP-protected body starts with the LLC/SNAP header `aa aa 03 00 00 00 88 8e`. All fields are **big-endian**.

Join request, client to host:

| Offset after LLC | Size | Field | Value |
|---|---|---|---|
| `0x00` | 2 | Type | `0x0201` |
| `0x02` | 2 | AID | From the association response |
| `0x04` | 2 | | `0x0001` |
| `0x06` | 2 | | `0x0100` |
| `0x08` | `0x28` | Node info | The client's, node ID 0 |

Join reply, host to client:

| Offset after LLC | Size | Field |
|---|---|---|
| `0x00` | 2 | Type, `0x0202` |
| `0x02` | 2 | Zero |
| `0x04` | 2 | Node ID given to the client |
| `0x06` | 6 | Client MAC |
| `0x0c` | 6 | Zero |
| `0x12` | 1 | Nodes in the network |
| `0x13` | 1 | Most nodes |
| `0x14` | 4 | Zero |
| `0x18` | 16 × `0x28` | Node table |

The request is 56 bytes with its LLC header, the reply 672.

### Node info

| Offset | Size | Field |
|---|---|---|
| `0x00` | 8 | Console ID |
| `0x08` | 20 | Name, 10 UTF-16 big-endian units, zero-padded |
| `0x1c` | 4 | Zero |
| `0x20` | 2 | Node ID |
| `0x22` | 6 | Zero |

A node table has 16 slots. A slot with node ID 0 is empty. miidrop gives itself the console ID `00 00` followed by its MAC.

## Session key

Both sides compute the same 16-byte CCMP key for a network:

```
iv  = MD5(comm ID as LE32 ‖ network ID as LE32 ‖ host MAC ‖ 8-bit ID as LE16)
key = AES-128-CTR(key = slot 0x2D normal key, counter = iv) applied to MD5(passphrase)
```

Mii Maker's passphrase is the ASCII string `EDIT_Mii_Studio`.

```mermaid
flowchart LR
    cid["Comm ID"] --> iv["MD5"]
    nid["Network ID"] --> iv
    hm["Host MAC"] --> iv
    id8["8-bit ID"] --> iv
    iv --> ctr["AES-128-CTR"]
    k2d["slot 0x2D normal key"] --> ctr
    pass["MD5 of EDIT_Mii_Studio"] --> ctr
    ctr --> key["Session key"]
```

Each network has a new network ID, so each has a different key. The keys are described on [Keys](Protocol-Keys).

## miidrop timing

### Join

| Step | Behaviour |
|---|---|
| Find | Scan rounds until a Mii Maker console with room is found (and, with `--host`, has that MAC). |
| Tune | Move to the host's channel. |
| Each handshake step | Sent up to 5 times, waiting 300 ms for the answer each time. |
| Refused | A deauthentication or disassociation from the host, or a nonzero status, ends the attempt. |
| Joined | Keepalives every 1.1 s from then on. |
| Leave | One deauthentication, reason 3. |

The client only accepts data frames from the host with From DS set, and treats a deauthentication or disassociation from the host as the end of the session. It also leaves when the host's node list no longer contains its node ID.

### Host

| Step | Behaviour |
|---|---|
| Start | Pick a network ID from the clock, start beaconing every 102.4 ms. |
| Authentication | Answered when no client is present, or for the client already present. |
| Association | Answered with AID 1. The MAC is remembered as the client. |
| First join request | Give node ID 2, update the beacon to `C:0` and two nodes, broadcast the node list, then send the join reply. |
| Repeated join request | Send the join reply again. |
| Silent client | Dropped after 10 s with no frame. The beacon goes back to `C:1`. |
| End | Three broadcast deauthentications, reason 2. |

### Link state

```mermaid
stateDiagram-v2
    [*] --> Scanning
    Scanning --> Authenticating: console with room found
    Authenticating --> Associating: authentication status 0
    Associating --> Joining: association status 0
    Joining --> Joined: join reply
    Authenticating --> Failed: refused or 5 tries without answer
    Associating --> Failed: refused or 5 tries without answer
    Joining --> Failed: 5 tries without answer
    Joined --> Left: deauthentication, or own node missing from node list
    Joined --> Left: miidrop leaves
    Left --> [*]
    Failed --> [*]
```
