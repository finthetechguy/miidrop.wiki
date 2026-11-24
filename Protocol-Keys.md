# Keys

Mii Maker's local transfer uses three keys. miidrop never ships any of them. They come from the user's own console.

Implemented in: `keys`, `uds::key`, `uds::beacon`.

## Keys and their uses

| Key | Size | Needed for | Used at |
|---|---|---|---|
| Slot `0x2D` normal key | 16 bytes | Joining and hosting | Encrypts the passphrase digest into the session key ([Link Setup](Protocol-Link-Setup)) |
| Slot `0x31` normal key | 16 bytes | Sending, receiving and reading wrapped Miis | AES-CCM key that wraps Mii records ([Mii Records](Protocol-Mii-Records)) |
| UDS beacon key | 16 bytes | Hosting; reading player names when scanning | AES-CTR key for the node list in beacons ([Discovery](Protocol-Discovery)) |

```mermaid
flowchart TD
    k2d["slot 0x2D key"] --> sk["Session key"]
    pass["Application passphrase"] --> sk
    net["Network ID and host MAC"] --> sk
    sk --> ccmp["CCMP on every data frame"]
    k31["slot 0x31 key"] --> mii["Mii record wrap and unwrap"]
    bk["UDS beacon key"] --> nodes["Beacon node list"]
```

Without the slot `0x2D` and slot `0x31` keys, miidrop can still scan for consoles and read plain `.cfsd` files, but it cannot connect, and cannot read wrapped records or containers. Without the beacon key, it can join a waiting console and scan, but cannot show player names, and a searching 3DS may not list the computer when it hosts. Without a beacon key, miidrop encrypts its node list with a zero key.

## Normal keys from a key pair

The console's AES engine derives a normal key from a key pair, X and Y. miidrop does the same for slot `0x31` when the key file has `KeyX` and `KeyY` instead of `KeyN`:

```
normal = rotl128( (rotl128(X, 2) XOR Y) + C, 87 )
C      = 0x1FF9E9AAC5FE0408024591DC5D52768A
```

X, Y and C are 128-bit big-endian numbers. The addition wraps at 2^128.

## Key file

miidrop reads a text file of `name=hex` lines, the same format as a console's `aes_keys.txt`. Names are matched without regard to case. Lines without `=` are ignored.

| Entry | Meaning |
|---|---|
| `slot0x2DKeyN` | Slot `0x2D` normal key, required |
| `slot0x31KeyN` | Slot `0x31` normal key |
| `slot0x31KeyX`, `slot0x31KeyY` | Slot `0x31` key pair, used when `KeyN` is missing |
| `udsBeaconKey` | UDS beacon key, optional |

The slot `0x2D` and slot `0x31` keys are required. Every entry is 16 bytes, 32 hex digits. A present entry with the wrong length is an error.

miidrop's key types never print their values.

## Where the keys come from

| Key | Source |
|---|---|
| Slot keys | The console's own `aes_keys.txt` dump |
| UDS beacon key | Embedded in the local wireless system module (NWM) |

## Application parameters

These are not secret. They are the same on every console and name Mii Maker's networks:

| Parameter | Value |
|---|---|
| Communication ID | `0x00020710` |
| 8-bit application ID | `1` |
| Passphrase | `EDIT_Mii_Studio` |
