# Choosing a Wi-Fi adapter

A 3DS or Wii U does not join a normal Wi-Fi network for Mii Maker's local transfer. The console that waits for players sends beacons for a small network of its own, and the other console joins it with raw 802.11 frames. To take part, miidrop needs a card that can:

- **listen in monitor mode**, to hear the beacons of nearby consoles.
- **inject frames**, to join or host a network and carry out the transfer.
- **acknowledge frames in monitor mode** (active monitor), because the console expects a link-layer ACK for every unicast frame it sends to miidrop.

Scanning works with monitor mode alone. Joining and hosting need all three.

## Checking your card

List your wireless interfaces:

```sh
iw dev
```

Then check what the card supports. Replace `wlan1` with your interface from the command above.

```sh
iw phy wlan1 info | grep -A12 "Supported interface modes"
iw phy wlan1 info | grep -i "active monitor"
```

Look for:

- `monitor` in the supported interface modes. Without it, miidrop cannot be used with this card.
- `Device supports active monitor (which will ACK incoming frames)`. Without this line, miidrop can scan with the card but cannot connect to a console.

## Channels

A console waiting in Mii Maker can pick any channel from 1 to 13. When scanning or joining, miidrop looks on channels 1, 6 and 11 first, then on the rest. When hosting, miidrop uses channel 6 unless specified otherwise.

## Tips

- A separate USB adapter is the easiest setup. Your main Wi-Fi stays connected while the adapter talks to the console.
- If the card is connected to a network, miidrop refuses to take it over. Disconnect it first, or use `--force` on the command line.
- If NetworkManager manages the card, miidrop releases it from NetworkManager while running and hands it back when it stops.
- Keep the adapter within a few metres of the console for the first test.

Next: [[Making the key file|Setup-Key-File]]
