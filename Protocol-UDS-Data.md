# UDS Data

After the join, every data frame between the nodes carries one UDS data packet. A short header names the data channel, a sequence number and the source and destination node. Two channels are used by UDS itself, for the node list and keepalives. Mii Maker uses its own channels for the [PRNN transport](Protocol-PRNN-Transport).

Implemented in: `uds::securedata`, `link`, `host`.

## Packet layout

The packet follows the LLC/SNAP header `aa aa 03 00 00 00 87 6d` (see [802.11 Frames and CCMP](Protocol-Frames-and-CCMP)). All fields are **big-endian**.

| Offset | Size | Field |
|---|---|---|
| `0x00` | 2 | Size of the packet, header included |
| `0x02` | 2 | `0x0001` |
| `0x04` | 2 | Size minus 4 |
| `0x06` | 2 | Data channel |
| `0x08` | 2 | Sequence number |
| `0x0a` | 2 | Destination node |
| `0x0c` | 2 | Source node |
| `0x0e` | ... | Payload |

The header is 14 bytes. A receiver drops a packet whose two size fields do not match the frame.

Each side keeps its own sequence counter, adding 1 for every packet it sends on any channel.

## Nodes

| Node ID | Meaning |
|---|---|
| 1 | The host |
| 2 | The client |
| `0xffff` | Every node (broadcast) |

A packet to node `0xffff` goes out as a broadcast data frame. A packet to one node goes out as a unicast frame to its MAC. A receiver keeps a packet addressed to its own node ID or to `0xffff`.

## Channels

| Channel | Sent by | Payload |
|---|---|---|
| `0x0101` | Host, to `0xffff` | Node list |
| `0x0103` | Client, to node 1 | Keepalive |
| 1 and 3 | Host | PRNN, see [PRNN Transport](Protocol-PRNN-Transport) |
| 2 and 4 | Client | PRNN |

### Node list

The host broadcasts the node list whenever a node joins or leaves.

| Offset | Size | Field |
|---|---|---|
| `0x00` | 2 | Zero |
| `0x02` | 1 | Nodes in the network |
| `0x03` | 1 | Most nodes |
| `0x04` | 4 | Zero |
| `0x08` | 16 × `0x28` | Node table, as in the join reply (see [Link Setup](Protocol-Link-Setup)) |

A client whose own node ID is missing from a node list has been dropped and leaves.

### Keepalive

The client sends a 1-byte payload `00` on channel `0x0103` to node 1 every 1.1 s. A host that hears nothing from its client for 10 s drops it.

## Example

A keepalive from node 2 to node 1 with sequence `0x00ba`, after decryption:

```
aa aa 03 00 00 00 87 6d   LLC/SNAP, ethertype 0x876d
00 0f                     size 15
00 01
00 0b                     size minus 4
01 03                     channel 0x0103
00 ba                     sequence
00 01                     to node 1
00 02                     from node 2
00                        payload
```
