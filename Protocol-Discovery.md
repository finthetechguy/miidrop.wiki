# Discovery

A console waiting for players in Mii Maker hosts a UDS network. It sends 802.11 beacons that carry Nintendo vendor elements describing the application, the network and the players already in it. A console that wants to join listens for these beacons on each channel. There are no probe requests.

Implemented in: `uds::beacon`, `uds::node`, `scan`.

## Channels

A host may pick any channel from 1 to 13 of the 2.4 GHz band. miidrop's scanner listens on each in turn, the usual ones first:

```
1, 6, 11, 2, 3, 4, 5, 7, 8, 9, 10, 12, 13
```

It stays 120 ms on each channel, slightly longer than one beacon interval. A scan runs 3 rounds over the list by default.

Channel and frequency map as usual for 2.4 GHz: channel `n` from 1 to 13 is `2407 + 5n` MHz, channel 14 is 2484 MHz.

## The beacon

A management frame, type 0, subtype 8.

| Field | Value |
|---|---|
| Duration | 0 |
| Address 1 (receiver) | `ff:ff:ff:ff:ff:ff` |
| Address 2 (transmitter) | The host's MAC |
| Address 3 (BSSID) | The host's MAC |
| Sequence | Running 12-bit sequence number |

Fixed fields:

| Offset in body | Size | Field | Value |
|---|---|---|---|
| 0 | 8 | Timestamp | TSF timestamp; miidrop sends microseconds since it started hosting |
| 8 | 2 | Beacon interval | 100 time units (102.4 ms) |
| 10 | 2 | Capability | `0x0431` |

Information elements, in order, as miidrop sends them:

| ID | Element | Contents |
|---|---|---|
| 0 | SSID | 8 zero bytes |
| 1 | Supported rates | `96 98 a4 b0 c8 e0 ec` |
| 3 | DS parameter | Channel number |
| 5 | TIM | `00 01 01 00` |
| 7 | Country | `4a 50 00 01 0d 14`: `JP`, channels 1 to 13, 20 dBm |
| 42 | ERP | `00` |
| 221 | Vendor | Nintendo element, type `0x14`: `00 1f 32 14 0a 00 00` |
| 221 | Vendor | Nintendo element, type `0x15`: network information, below |
| 221 | Vendor | Nintendo element, type `0x18`: encrypted node list, below |
| 221 | Vendor | Nintendo element, type `0x19`: rest of the node list, when it does not fit one element |

All supported rates are marked basic. A frame is recognised as a UDS beacon when it is a beacon and carries a Nintendo type `0x15` element. A scanner reads the channel from the DS element and the host's rates from the supported and extended rates elements.

## Nintendo vendor elements

Each starts with the Nintendo OUI `00 1f 32` and a type byte.

### Network information, type `0x15`

Offsets are from the start of the element data, OUI included. Multi-byte fields are **big-endian**.

| Offset | Size | Field |
|---|---|---|
| `0x00` | 3 | OUI `00 1f 32` |
| `0x03` | 1 | Type, `0x15` |
| `0x04` | 4 | Communication ID |
| `0x08` | 1 | 8-bit application ID |
| `0x09` | 1 | Update counter |
| `0x0a` | 2 | Attributes |
| `0x0c` | 4 | Network ID |
| `0x10` | 1 | Nodes in the network |
| `0x11` | 1 | Most nodes allowed |
| `0x12` | 2 | `00 01` |
| `0x14` | 11 | Zero |
| `0x1f` | 20 | SHA-1 digest |
| `0x33` | 1 | Length of the application data |
| `0x34` | ... | Application data |

The digest is SHA-1 over the whole element data with the digest field set to zero.

For Mii Maker:

| Field | Value |
|---|---|
| Communication ID | `0x00020710` |
| 8-bit application ID | `1` |
| Most nodes | 2 |
| Attributes | `0x8000` when miidrop hosts |
| Application data | 8 bytes: `C:1` and five zero bytes while the host is waiting for a player, `C:0` and five zero bytes once one has joined |

A host adds 2 to the update counter each time the information changes. miidrop starts it at 2.

A console is only joinable when its application data starts with `C:1` and it has fewer nodes than its maximum.

### Node list, types `0x18` and `0x19`

The node list is encrypted with AES-128-CTR under the UDS beacon key (see [Keys](Protocol-Keys)). Its plaintext is:

| Offset | Size | Field |
|---|---|---|
| `0x00` | 16 | MD5 digest of the bytes from `0x10` to the end |
| `0x10` | 2 | Zero |
| `0x12` | `0x1e` × most nodes | One entry per node slot; unused slots are zero |

Each entry:

| Offset | Size | Field |
|---|---|---|
| `0x00` | 8 | Console ID, big-endian |
| `0x08` | 20 | Name, 10 UTF-16 **big-endian** units, zero-padded |
| `0x1c` | 2 | Node ID, big-endian |

The 16-byte CTR counter block:

| Offset | Size | Field |
|---|---|---|
| 0 | 6 | Host MAC |
| 6 | 4 | Communication ID, little-endian |
| 10 | 1 | 8-bit application ID |
| 11 | 1 | Zero |
| 12 | 4 | Network ID, little-endian |

The ciphertext is split into chunks of `0xfa` bytes. The first goes in a type `0x18` element, any further ones in type `0x19` elements. A reader joins them, decrypts as many bytes as the node slots need, and checks the MD5 digest. With a wrong key the digest does not match and the list is ignored.

```mermaid
flowchart LR
    ie["Beacon"] --> t14["221: type 0x14"]
    t14 --> t15["221: type 0x15<br/>network info, SHA-1"]
    t15 --> t18["221: type 0x18<br/>node list, AES-CTR"]
    t18 --> t19["221: type 0x19<br/>more, if needed"]
```

## What a scanner learns

From a beacon, a scanner reads:

| Item | Source |
|---|---|
| MAC | Address 2 |
| Channel | DS parameter element |
| Rates | Supported and extended rates elements |
| Application | Communication ID and 8-bit ID |
| Network ID, nodes, update counter, attributes | Type `0x15` element |
| Whether the host has room | Application data and node counts |
| Player names | Type `0x18` and `0x19` elements, with the beacon key |
| Signal | Radiotap header |

miidrop's scanner keeps only beacons for Mii Maker. It reports each console once, and again when anything but the signal changes.
