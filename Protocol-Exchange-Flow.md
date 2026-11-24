# Exchange Flow

Once a client has joined, the two nodes trade control messages and containers over [PRNN connections](Protocol-PRNN-Transport). Each side first says it is ready. After that either side may send a Mii, and the receiver answers with a verdict.

Implemented in: `session`.

## Control messages

A control message is 8 bytes, sent as the data of one connection on the sender's control channel (its node ID + 2). Both words are little-endian.

| Offset | Size | Field |
|---|---|---|
| 0 | 4 | Kind |
| 4 | 4 | Word |

| Kind | Name | Sent when |
|---|---|---|
| 0 | Ready | The user at this side confirmed the connection |
| 1 | Receiving | The peer opened a bulk connection to send a Mii |
| 2 | Accepted | A received Mii was valid and was kept |
| 5 | Rejected | A received Mii could not be read or failed the checks |

The word is carried over from one message to the next, the way a console does. It starts at 0 and becomes `0x50` from the first Accepted message on, which is the value a 3DS writes there.

## Sequence

```mermaid
sequenceDiagram
    participant A as Sender of the Mii
    participant B as Receiver of the Mii
    B->>A: Ready (control)
    A->>B: Ready (control)
    A->>B: RST on B's bulk channel
    Note over A: Waits 1 s after its Ready was acknowledged
    A->>B: Container (bulk connection: SYN, data, FIN)
    B->>A: Receiving (control), on the SYN
    B->>A: Accepted or Rejected (control), after the FIN
```

The ready messages may come in either order. Both directions work the same way, and the same pair of nodes can trade several Miis in one session.

### Rules

| Rule | Behaviour |
|---|---|
| Ready | Each side sends Ready once. miidrop sends its own after it has received the peer's. |
| Ready done | A side is ready when it has received the peer's Ready and its own Ready has been acknowledged. |
| RST after Ready | When its own Ready is acknowledged, a side sends a RST on the channel the peer sends containers on. This clears any half-open connection left from before. |
| Settle | A container goes out no earlier than 1 s after the sender's Ready was acknowledged, about the time a person at a console would take. |
| One at a time | Each side has at most one control connection and one bulk connection open. Further control messages wait in a queue. |
| Receiving | When a peer opens a bulk connection (its SYN arrives), the receiver queues Receiving. |
| Verdict | When the container is complete (its FIN arrives), the receiver unwraps the Mii and checks it, then queues Accepted or Rejected. |
| Restart | If the receiver resets the bulk connection while a container is in flight, the sender opens a new connection with the same container, up to 3 times. |
| Give up | A connection not acknowledged within 30 s fails the session. |

### When a Mii is accepted

The receiver accepts a container only when all of these hold:

1. It is a `CFPB` container with a record slot in use (see [Containers](Protocol-Containers)).
2. The record unwraps under the slot `0x31` key and its tag matches (see [Mii Records](Protocol-Mii-Records)).
3. The record's CRC is valid.
4. The record passes every check in [What a receiver refuses](Protocol-Mii-Records#what-a-receiver-refuses).

miidrop applies the same rules. A received record that fails them is still handed to the user, marked as rejected, and the console is told it was rejected.

### What the sender learns

The sender of a Mii waits for Receiving, then for the verdict. Accepted means the console kept the Mii. Rejected means it refused it.

## Ending

| Side | Ending |
|---|---|
| Client | Keeps answering for a short while after the last message, so retransmitted segments still get acknowledged (1 s from the command line, 0.5 s from the app helper), then sends a deauthentication. |
| Host | Sends three broadcast deauthentications. |
| Either | A deauthentication from the peer, a node list without the client, or a silent client ends the session. |

## Session state

```mermaid
stateDiagram-v2
    [*] --> Joined
    Joined --> PeerReady: peer's Ready received
    Joined --> OwnReady: own Ready acknowledged
    PeerReady --> Ready: own Ready acknowledged
    OwnReady --> Ready: peer's Ready received
    Ready --> Sending: container queued, 1 s after own Ready
    Sending --> Waiting: Receiving received
    Waiting --> Ready: Accepted or Rejected received
    Ready --> Receiving: peer's SYN on its bulk channel
    Receiving --> Ready: FIN, verdict sent
    Ready --> Left: peer left
    Sending --> Failed: not acknowledged in 30 s
```
