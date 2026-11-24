# First transfer from the command line

These examples use `wlan1` as the adapter and `aes_keys.txt` as the key file. Replace both with your own.

## Where data is kept

| What | Option | Variable | Default |
| --- | --- | --- | --- |
| Key file | `--keys` | `MIIDROP_KEYS` | none |
| Received Mii | `receive -o` | | `<Mii ID>.cfsd` in the current folder |

Radio commands run with `sudo`, so files they write are owned by root. Pass `-o` to choose where a received Mii goes.

## 1. Find waiting consoles

On the console, open Mii Maker and choose **Wait for Players**. Then:

```sh
sudo miidrop --keys aes_keys.txt scan -i wlan1
```

Each console heard is printed as one JSON line:

| Field | Meaning |
| --- | --- |
| `host` | The console's MAC address |
| `channel` | The channel its network is on |
| `network_id` | The network's ID, in hex |
| `nodes` | Players in the network and the most it allows |
| `available` | Whether the console is waiting for a player |
| `signal` | Signal in dBm |
| `names` | Player names, when the key file has `udsBeaconKey` |

The key file is optional for scanning. If nothing appears, see [[Troubleshooting|Setup-Troubleshooting]].

## 2. Send a Mii

```sh
sudo miidrop --keys aes_keys.txt send -i wlan1 mii.cfsd
```

miidrop joins the first waiting console, waits for both sides to be ready, sends the Mii and prints whether the console accepted it. Confirm on the console when it asks.

## 3. Receive a Mii

```sh
sudo miidrop --keys aes_keys.txt receive -i wlan1 -o mii.cfsd
```

Send a Mii from the console. miidrop saves it, prints its fields as JSON, and tells the console whether it was accepted.

### Hosting instead of joining

To let a 3DS that is searching for players find the computer, add `--wait`:

```sh
sudo miidrop --keys aes_keys.txt receive -i wlan1 --wait
```

Then choose **Search for Players** in Mii Maker on the 3DS and pick the computer.

### Connect options

These apply to `send` and `receive`.

| Option | Default | Meaning |
| --- | --- | --- |
| `-i`, `--interface` | | Wireless interface to take over. |
| `--host MAC` | any | Only join the console with this MAC address. |
| `--name` | `miidrop` | Name the console shows for this computer, up to 10 characters. |
| `--timeout` | `300` | Seconds to wait for each step that needs someone at the console. |
| `--wait` | off | Host a network and wait for a searching console instead of joining one. |
| `--channel` | `6` | Channel to host on, 1 to 13. Only with `--wait`. |
| `--force` | off | Take the interface even if it is connected to a network. |

Press Ctrl+C to stop waiting.

## Other commands

| Command | What it does |
| --- | --- |
| `miidrop info FILE` | Print a record, wrapped record or container as JSON, with every field and any reason a console would refuse it. |
| `miidrop wrap IN OUT [--container [--wii-u]]` | Protect a record for sending, optionally inside a 512-byte container. |
| `miidrop unwrap IN OUT` | Recover the plain record from a wrapped record or container. |
| `miidrop decode CAPTURE.pcap` | Decrypt the Mii Maker sessions in a packet capture and print each message as JSON. |
| `miidrop scan -i IFACE [--rounds N] [-v]` | List waiting consoles. `--rounds` passes over all channels (default 3); `-v` reports frames per channel. |
| `miidrop serve -i IFACE` | Radio helper for the desktop app. Not meant to be run by hand. |

`miidrop --help` lists every command. `miidrop <command> --help` shows its options.

Next: [[Miis, the library and files|Setup-Library-and-Files]]
