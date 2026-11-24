# Linux Backend

`LinuxRadio` is the Linux implementation of the library's `Radio` trait (see [Radio Interface](Protocol-Library-Radio)). It is separate from the protocol code. It is compiled only on Linux, and nothing else in the library depends on it. It takes over one wireless card, creates its own monitor interfaces with `iw` and `ip`, and sends and receives raw frames on a packet socket.

Implemented in: `radio::linux`.

## Requirements

| Requirement | Why |
|---|---|
| Root, or `CAP_NET_ADMIN` and `CAP_NET_RAW` | Creating interfaces and opening a raw packet socket |
| `iw` | Reading card capabilities, adding and deleting interfaces, setting the channel |
| `ip` (iproute2) | Bringing interfaces up and down, setting the MTU |
| A card with monitor mode | Receiving every frame and injecting frames |
| A card with active monitor mode | Acknowledging unicast frames from the console, needed to join or host |
| `nmcli` | Optional. Used only when NetworkManager is present. |

## Capabilities

The backend finds the card's phy with `iw dev <interface> info` (the `wiphy N` line), then reads `iw phy phyN info`:

- **monitor**: a `* monitor` line under "Supported interface modes".
- **active monitor**: the text `active monitor` anywhere in the output.

A card without monitor mode is refused. A card without active monitor mode is opened as a plain monitor: scanning works, but the command line and the app helper refuse to join or host with it, since the console would never see its frames acknowledged.

```mermaid
flowchart TD
    open["LinuxRadio::open(interface, force)"] --> conn{"Interface connected to a network, and not forced?"}
    conn -- yes --> err1["Error: use another card or force it"]
    conn -- no --> caps["Read capabilities with iw phy info"]
    caps --> mon{"Supports monitor?"}
    mon -- no --> err2["Error"]
    mon -- yes --> act{"Active monitor supported?"}
    act -- yes --> active["Monitor with the active flag"]
    act -- no --> plain["Plain monitor: scanning only"]
```

## Opening the card

```mermaid
sequenceDiagram
    participant B as LinuxRadio
    participant S as System
    B->>S: iw dev IF link (must say Not connected unless forced)
    B->>S: iw dev IF info, iw phy phyN info
    B->>S: flock /run/lock/miidrop-phyN.lock
    B->>S: iw dev miidropN del, miidropNt del (leftovers)
    B->>S: nmcli device set IF managed no, if managed
    B->>S: Create the monitor interfaces
    B->>S: socket(AF_PACKET, SOCK_RAW, ETH_P_ALL), bind to the monitor
    B->>S: Read /sys/class/net/miidropN/address
```

`IF` is the user's interface and `N` its phy number. The monitor interface is named `miidropN`. Its helper is `miidropNt` (tuner).

### NetworkManager

If NetworkManager manages the card (`nmcli -t -f DEVICE,STATE device` lists it as anything but unmanaged), the backend sets it unmanaged with `nmcli` before creating its interfaces.

### Interfaces

```
iw phy phyN interface add miidropN type monitor flags active    (flags active only when supported)
ip link set miidropN down
ip link set miidropN mtu 2000
ip link set IF down
iw phy phyN interface add miidropNt type monitor
ip link set miidropNt up
ip link set miidropN up
```

An active monitor gets no channel of its own, so a plain monitor (`miidropNt`) is brought up first to hold the channel.

### MTU

The monitor's MTU is set to 2000 so a full 1464-byte PRNN segment fits with its UDS, LLC, 802.11, CCMP and radiotap headers.

## Channels

`set_channel(c)` runs `iw dev miidropN set channel c`.

## MAC address

The backend does not change the card's address. It reads the monitor's MAC from `/sys/class/net/miidropN/address` and reports it from `mac()`. The command line and helper build the console ID they present from it.

## Sending

`send(frame)`:

1. Checks whether address 1 is broadcast.
2. Builds the 12-byte radiotap header with rate 4 (2 Mbit/s), and the no-ACK TX flag for broadcast frames (see [802.11 Frames and CCMP](Protocol-Frames-and-CCMP)).
3. Writes header and frame to the packet socket with `send`.

## Receiving

`recv(timeout)`:

1. Waits on the socket with `poll` until the timeout.
2. Reads one packet with `recvfrom`.
3. Skips packets the kernel marks as outgoing, which are the backend's own injected frames.
4. Parses the radiotap header. Skips packets that do not parse or have a bad FCS.
5. Returns the frame without radiotap header or FCS.

## Locking and restoring

Only one miidrop may use a card. The backend takes an exclusive, non-blocking `flock` on `/run/lock/miidrop-phyN.lock` and fails if another process holds it.

When the radio is dropped, it puts the card back:

```mermaid
flowchart LR
    drop["LinuxRadio dropped"] --> del["iw dev miidropN, miidropNt del"]
    del --> up["ip link set IF up, if it was up"]
    up --> nm["nmcli managed yes, if it was managed"]
    nm --> lock["Release the phy lock"]
```

The lock is released last, after the card has been restored.

## Finding cards

The desktop app lists wireless interfaces from `/sys/class/net`: every entry with a `phy80211` child, skipping names that start with `miidrop`. Interfaces that are not connected (no carrier) are listed first, and connected ones are marked.

## Related

- [Linux Helper and polkit](Protocol-Linux-Helper): how the desktop app gets a privileged process that owns the radio.
- [Radio Interface](Protocol-Library-Radio): the trait this backend implements.
