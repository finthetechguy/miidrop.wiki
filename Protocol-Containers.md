# Containers

A Mii travels between consoles inside a 512-byte container, sent as the data of one [PRNN connection](Protocol-PRNN-Transport) on the sender's bulk channel. The container holds a header, a slot bitmap and one or more [wrapped Mii records](Protocol-Mii-Records#encryption).

Implemented in: `container`.

## Layout

All integers are little-endian.

| Offset | Size | Field |
|---|---|---|
| `0x00` | 4 | Length word |
| `0x04` | 4 | Magic `CFPB` |
| `0x08` | 16 | Slot bitmap: bit `i` set means slot `i` holds a record |
| `0x18` | 2 | Number of slots |
| `0x1a` | 2 | Zero |
| `0x1c` | `0x70` each | Wrapped records, one per slot |
| | | Zero to the end of the 512 bytes |

### Length word

| Sender | Value |
|---|---|
| 3DS | `0xa0` |
| Wii U | `0xf0` |

miidrop writes the 3DS value by default. `miidrop wrap --container --wii-u` writes the Wii U one.

### Slots

Slot `i` is at `0x1c + i × 0x70`. Bit `i % 8` of bitmap byte `i / 8` marks it in use. The bitmap has room for 128 slots, but a 512-byte container only fits 4 wrapped records.

A container miidrop builds has one slot: bitmap byte `0x08` is `01`, the slot count is 1, and the record sits at `0x1c` to `0x8b`.

## Reading

To find the Mii in a received container, miidrop:

1. Checks the magic `CFPB` at offset 4.
2. Takes the slot count, limited by how many slots fit in the data and by 128.
3. Picks the first slot whose bit is set.
4. Returns its `0x70` bytes for unwrapping.

A container without a set slot, or one too short to hold a record, is refused.

```mermaid
flowchart LR
    len["Length word<br/>0xa0 or 0xf0"] --> magic["CFPB"]
    magic --> bitmap["Slot bitmap"]
    bitmap --> count["Slot count"]
    count --> rec["Wrapped record, 0x70"]
    rec --> zero["Zero padding to 512"]
```
