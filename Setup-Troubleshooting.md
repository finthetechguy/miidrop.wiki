# Troubleshooting

## Scanning finds no consoles

- Check the console is in Mii Maker and waiting for players (**Wait for Players** on a 3DS). A console that is searching for players sends no beacons; use **Host** or `--wait` for that instead.
- Wireless must be on for the console.
- Move the adapter closer to the console.
- Check the card supports monitor mode. See [[Choosing a Wi-Fi adapter|Setup-Wireless-Adapter]].
- The adapter may be connected to a network. Disconnect it, or use `--force`.
- Run `miidrop scan -v` to see how many frames each channel delivered. Zero frames everywhere points to the card or driver, not the console.

## The console is found but joining fails

- The card must support active monitor mode, or the console never hears an acknowledgement and gives up. See [[Choosing a Wi-Fi adapter|Setup-Wireless-Adapter]].
- A console that already has a player is shown as **Busy** and cannot be joined.
- The console may have left the waiting screen. Choose **Wait for Players** again.

## A searching 3DS does not list the computer

- Hosting needs `udsBeaconKey` in the key file. See [[Making the key file|Setup-Key-File]].
- Try another channel with `--channel`.

## The console refuses a Mii

- Open the Mii in the library or run `miidrop info` to see the reason. A console refuses a Mii with a bad CRC, an out-of-range field, an invalid birthday, an empty name, or `%` or `\` in a name. See [Mii Records](Protocol-Mii-Records#what-a-receiver-refuses).

## Errors

| Message | Cause and fix |
| --- | --- |
| `needs root or CAP_NET_ADMIN and CAP_NET_RAW` | Radio commands need root. Run them with `sudo`. |
| `no key file: pass --keys or set MIIDROP_KEYS` | Name the key file with `--keys` or the `MIIDROP_KEYS` variable. |
| `key file: slot0x2DKeyN missing` | The key file lacks the slot `0x2D` key. Start from a full `aes_keys.txt`. |
| `key file: slot0x31KeyX/KeyY missing` | The key file lacks the slot `0x31` key. Start from a full `aes_keys.txt`. |
| `key file: ... is not 16 hex bytes` | An entry in the key file has the wrong length or bad characters. |
| `... is connected to a network; use another card or force it` | Disconnect the card, or use `--force`. |
| `... does not support monitor mode` | The card cannot be used with miidrop. |
| `... cannot acknowledge frames in monitor mode, so it cannot connect` | The card has no active monitor mode. It can only scan. |
| `phyN is already in use by another miidrop` | Another miidrop, or the app's helper, holds the card. Stop it first. |
| `no console is waiting` | No console with room was found before `--timeout` ran out. |
| `host refused authentication`, `host refused association` | The console turned the computer away. It may already have a player. |
| `no answer to ...` | The console did not answer. Move closer, and check the card supports active monitor mode. |
| `the other console left` | The console left Mii Maker's transfer screen. |
| `the console rejected ...` | The console refused the Mii. See above. |
| `the key file has no udsBeaconKey, so a searching console may not list this computer` | A warning when hosting. Add `udsBeaconKey`. |
| App: **Choose your key file first** | Set the key file in **Preferences**. |
| App: **This card cannot ACK frames, transfers may fail** | The card has no active monitor mode. |
| App: **Without 'udsBeaconKey' the console will list no players** | Add `udsBeaconKey` to the key file to host. |
| App: **Miidrop was not given access to the wireless card** | The polkit password prompt was dismissed or refused. Try again. |
| App: ***name* would be refused: ...** | The Mii fails the check a console applies. It was not sent. |

## My Wi-Fi stopped working

miidrop takes over the adapter while it runs and puts it back when it stops. If the process was killed, the card can be left down, still unmanaged by NetworkManager, or with an extra monitor interface. Unplug and replug the adapter, or reset it:

```sh
sudo ip link set wlan1 up
sudo nmcli device set wlan1 managed yes
iw dev
```

Remove any extra monitor interface `iw dev` lists for the card, such as `miidrop0` or `miidrop0t`, with `sudo iw dev NAME del`.
