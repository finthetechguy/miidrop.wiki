# Overview and requirements

This section takes you from nothing to a working Mii transfer with a 3DS or Wii U.

## What you need

### Hardware

- A computer running Linux.
- A USB or internal Wi-Fi adapter that supports **monitor mode**, **frame injection** and **active monitor mode** (for example one using the `ath9k` driver). The card cannot stay on your home network while miidrop is using it. See [[Choosing a Wi-Fi adapter|Setup-Wireless-Adapter]].
- Your own Nintendo 3DS/2DS family console with custom firmware, to dump the keys from. The consoles you transfer Miis with afterwards do not need custom firmware.

### Software

- Rust 1.85 or newer.
- `iw` and `ip` (iproute2).
- For the desktop app: Python 3.10 or newer, GTK 4, libadwaita 1.6 or newer, PyGObject 3.48 or newer, polkit, and maturin to build the Python module.

### Files from your console

| File | Used for | Needed for |
| --- | --- | --- |
| `aes_keys.txt` | The hardware key for slot `0x2D` (local wireless session key) and slot `0x31` (Mii records). | Sending and receiving. |
| UDS beacon key | Reading and writing the encrypted player list in beacons. | Hosting, so a searching 3DS lists the computer. Optional for joining. |

All keys must come from a console you own. miidrop does not ship any keys.

## Safety and privacy

- While miidrop is connected, scanning or hosting, it takes over the Wi-Fi card. Normal Wi-Fi on that card stops until it finishes.
- miidrop transmits from the card's own MAC address. The console ID it presents to the other console is made from that address.
- Miis you receive are kept as plain 96-byte files in the library folder. They are only read and shown, never run.
- Pictures of Miis are off by default. When turned on, each Mii's data is sent to the picture server. See [[Miis, the library and files|Setup-Library-and-Files#pictures]].

Next: [[Choosing a Wi-Fi adapter|Setup-Wireless-Adapter]]
