# PRNN Transport

Mii Maker runs a small TCP-like transport over [UDS data](Protocol-UDS-Data). Each message, a control message or a container, travels in its own short one-way connection: a SYN, the data, and a FIN, each acknowledged by the receiver. miidrop calls it PRNN after the magic bytes at the start of every segment.

Implemented in: `prnn`.

## Channels

Each node sends its own connections on two data channels, named after its node ID:

| Channel | Use |
|---|---|
| Node ID | Bulk: containers |
| Node ID + 2 | Control: 8-byte control messages |

So the host (node 1) opens connections on channels 1 and 3, and the client (node 2) on channels 2 and 4. The receiver answers each segment on the same channel, so ACKs for the host's bulk connection also travel on channel 1.

Every PRNN segment, in both directions, is sent to node `0xffff`, so it travels as a broadcast data frame. Receivers keep only packets from the other node.

## Segment layout

Every segment is a full 1464 bytes. The header is 24 bytes and the unused tail is zero. Multi-byte fields are little-endian.

| Offset | Size | Field |
|---|---|---|
| `0x00` | 4 | Magic `PRNN` |
| `0x04` | 4 | Sequence number |
| `0x08` | 4 | Acknowledgement number |
| `0x0c` | 2 | Zero |
| `0x0e` | 2 | Flags |
| `0x10` | 4 | Length of the data |
| `0x14` | 2 | Window |
| `0x16` | 2 | Zero |
| `0x18` | ... | Data, at most 1440 bytes |

Flags:

| Bit | Value | Name |
|---|---|---|
| 0 | `0x01` | ACK |
| 1 | `0x02` | RST |
| 3 | `0x08` | SYN |
| 4 | `0x10` | FIN |

A segment with a length above 1440, or past the end of the packet, is ignored.

## A connection

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    S->>R: SYN, seq = ISN
    R->>S: ACK, ack = ISN + 1, window 0x800
    S->>R: Data, seq = ISN + 1, len n
    S->>R: FIN, seq = ISN + 1 + n
    R->>S: ACK, ack = ISN + 1 + n
    R->>S: ACK, ack = ISN + 2 + n
```

- SYN and FIN each use one sequence number. Data uses one per byte.
- The sender sends the SYN alone. Once it is acknowledged, it sends every data segment and the FIN back to back.
- ACKs are cumulative. An ACK carries flag `0x01`, the acknowledgement number, window `0x0800`, and no data.
- The whole message must fit the window, `0x800` bytes. A Mii container is one 512-byte data segment.
- A RST (flag `0x02`, all else zero) aborts the connection.

### Sender timers

| Rule | Value |
|---|---|
| SYN resend | Every 200 ms until acknowledged |
| Data and FIN resend | Every 50 ms until acknowledged |
| Give up | 30 s after the connection was opened |
| Initial sequence number | Milliseconds of the wall clock at start, plus milliseconds since start |

An ACK only counts when it equals the end of a segment already sent. It then retires that segment and every one before it.

### Receiver rules

| Segment | Receiver does |
|---|---|
| SYN | Opens the connection, expects `seq + 1` next, answers with that ACK. A SYN with a new sequence number starts a new message. |
| Data at the expected sequence | Keeps the data, moves the expected sequence on, answers with an ACK. |
| Data already received | Answers with an ACK of the expected sequence again, so a sender that lost the ACK can move on. |
| FIN at the expected sequence | Closes the connection, hands the message up, answers with an ACK one past the FIN. |
| Repeated FIN | Answers with the same ACK again. |
| RST | Closes the connection. |
| Anything before the first SYN | Ignored. |

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: SYN
    Open --> Open: data at expected sequence
    Open --> Open: SYN with a new sequence number, message restarted
    Open --> Closed: FIN, message delivered
    Open --> Closed: RST
    Closed --> Open: next SYN
```
