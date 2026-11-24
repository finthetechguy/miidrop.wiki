# Protocol Overview

Pages in the Protocol section, in reading order:

**The Mii Maker transfer protocol**

- [Protocol Overview](Protocol-Overview)
- [Discovery](Protocol-Discovery)
- [Link Setup](Protocol-Link-Setup)
- [802.11 Frames and CCMP](Protocol-Frames-and-CCMP)
- [UDS Data](Protocol-UDS-Data)
- [PRNN Transport](Protocol-PRNN-Transport)
- [Exchange Flow](Protocol-Exchange-Flow)
- [Containers](Protocol-Containers)
- [Mii Records](Protocol-Mii-Records)
- [Keys](Protocol-Keys)

**The miidrop library**

- [Library Modules](Protocol-Library-Modules)
- [Radio Interface](Protocol-Library-Radio)
- [Simulated Console](Protocol-Library-Simulation)

**The Linux backend**

- [Linux Backend](Protocol-Linux-Backend)
- [Linux Helper and polkit](Protocol-Linux-Helper)

## What this section covers

Mii Maker on the 3DS and Wii U can send a Mii to a nearby console over local wireless. It uses UDS, Nintendo's local wireless service: one console hosts a small encrypted network and sends beacons, the other joins it, and both then send data frames to each other. On top of UDS, Mii Maker runs a small reliable stream, named PRNN after its magic bytes, and trades a few control messages and one 512-byte container holding an encrypted Mii.

The section has three parts:

1. **The protocol.** How consoles find each other, join the network, carry data over it, and what the Mii looks like. This part is independent of miidrop.
2. **The miidrop library.** How the `miidrop` crate implements the protocol. This code is platform-neutral. It talks to the radio only through a small trait and never runs system commands.
3. **The Linux backend.** One implementation of that radio trait, for Linux. It lives in the same crate as the `radio::linux` module, is compiled only on Linux, and nothing else in the crate depends on it. It sets up monitor interfaces with `iw` and `ip` and injects frames on a raw packet socket. The desktop app runs it in a helper process started through polkit.

## The stack

```mermaid
flowchart TB
    subgraph content["Content"]
        mii["Mii record, AES-CCM wrapped"]
        container["CFPB container, 512 bytes"]
        control["Control messages: ready, receiving, verdict"]
    end
    subgraph transport["Transport"]
        prnn["PRNN connections: SYN, data, FIN, ACK"]
    end
    subgraph uds["UDS"]
        data["UDS data header: channel, source and destination node"]
        join["EAPoL join request and reply, node list, keepalive"]
    end
    subgraph link["Link"]
        ccmp["802.11 data frames, CCMP with the session key"]
        assoc["Authentication and association"]
        beacon["Beacons with Nintendo vendor elements"]
    end
    subgraph radio["Radio"]
        trait["Radio trait: mac, set_channel, send, recv"]
        backend["Backend, for example Linux monitor mode"]
    end
    mii --> container
    container --> prnn
    control --> prnn
    prnn --> data
    data --> ccmp
    join --> ccmp
    assoc --> trait
    beacon --> assoc
    ccmp --> trait
    beacon --> trait
    trait --> backend
```

From the bottom up:

| Layer | What it does | Page |
|---|---|---|
| Radio | Sends and receives raw 802.11 frames on a 2.4 GHz channel. | [Radio Interface](Protocol-Library-Radio) |
| Discovery | The waiting console sends beacons with Nintendo vendor elements naming the application, the network and its players. | [Discovery](Protocol-Discovery) |
| Link setup | The joining console authenticates, associates, then asks to be admitted with an EAPoL message. Both derive the session key from the network ID and host MAC. | [Link Setup](Protocol-Link-Setup) |
| 802.11 and CCMP | Data frames between the two nodes, protected with CCMP. | [802.11 Frames and CCMP](Protocol-Frames-and-CCMP) |
| UDS data | A header naming the data channel and the source and destination node of each packet; keepalives and the node list. | [UDS Data](Protocol-UDS-Data) |
| PRNN transport | A small TCP-like transport. Each message travels in its own short one-way connection. | [PRNN Transport](Protocol-PRNN-Transport) |
| Exchange | Ready messages, then a container, then a verdict. | [Exchange Flow](Protocol-Exchange-Flow) |
| Container | The 512-byte block a wrapped Mii travels in. | [Containers](Protocol-Containers) |
| Mii | The 96-byte Mii record, encrypted with AES-CCM. | [Mii Records](Protocol-Mii-Records) |

Keys used at each layer are listed on [Keys](Protocol-Keys).

## Transfer example

```mermaid
sequenceDiagram
    participant H as Host (waiting console)
    participant C as Client (joining console)
    H-->>C: Beacons, every 102.4 ms
    C->>H: Authentication
    H->>C: Authentication
    C->>H: Association request
    H->>C: Association response
    C->>H: EAPoL join request
    H->>C: EAPoL join reply: node ID 2 and node table
    H-->>C: Node list
    Note over H,C: Both sides on the session key
    H->>C: Ready
    C->>H: Ready
    C->>H: Container with the Mii
    H->>C: Receiving
    H->>C: Accepted or rejected
    C->>H: Deauthentication on leaving
```

Either side may send a Mii once both are ready. Every message after the join is one PRNN connection carried in UDS data packets. The full sequence and the rules each side follows are on [Exchange Flow](Protocol-Exchange-Flow).

## Terms

| Term | Meaning |
|---|---|
| UDS | Nintendo's local wireless service, used by many 3DS applications for local play. |
| Application | Named by a communication ID and an 8-bit ID. Mii Maker is `0x00020710` and `1`. |
| Host | The console that runs the network and sends beacons. Its MAC is the BSSID. Its node ID is 1. In Mii Maker this is the console that chose **Wait for Players**. |
| Client | The console that joins the network. Its node ID is 2. In Mii Maker this is the console that chose **Search for Players**. |
| Node | A member of the network, host or client, with a console ID, a name and a node ID. |
| Network ID | 32-bit value the host picks for each network. It feeds the session key and is the SSID clients associate with. |
| Session key | The CCMP key of one network. |
| Data channel | A 16-bit number in the UDS header that keeps different streams apart. |
| Container | The 512-byte `CFPB` block one wrapped Mii travels in. |
| Record | The 96-byte Mii. |
