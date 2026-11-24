# Making the key file

Local wireless links are encrypted, and the encryption key is derived from secrets stored in every 3DS. Miis are also encrypted inside the transfer. miidrop needs those secrets from your own console. They all go into one text file, the **key file**.

## What the key file contains

The key file is your dumped `aes_keys.txt`, with one extra line if you want to host.

| Entry | Size | Required | Used for |
| --- | --- | --- | --- |
| `slot0x2DKeyN` | 16 bytes | Yes | Deriving the session key of each local wireless network. |
| `slot0x31KeyN`, or both `slot0x31KeyX` and `slot0x31KeyY` | 16 bytes | Yes | Encrypting and decrypting Mii records. |
| `udsBeaconKey` | 16 bytes | No | Reading and writing the player list in beacons. Needed for hosting, so a searching 3DS lists the computer. |

## 1. Dump `aes_keys.txt` from your console

These steps require [GodMode9](https://github.com/d0k3/GodMode9) on a console with custom firmware.

<details>
<summary><b>1. <code>aes_keys.txt</code>:</b> AES keyslots</summary>
<br>
Contains `0x2D` and `0x31` keys.

1. Start GodMode9 on your modded (boot9strap) 3DS.
    - Hold START while booting and select GodMode9 if prompted.
2. Run the 'DumpKeys' script, which exports `sdcard/gm9/aes_keys.txt`.
    - Press HOME -> Scripts... -> DumpKeys
    - If missing, download <a href="https://raw.githubusercontent.com/Zapeth/citra/master/dist/dumpkeys/DumpKeys.gm9">DumpKeys</a>
    and place in `<3DS SD Card>/gm9/scripts/`
3. Insert SD Card and copy `<3DS SD Card>/gm9/aes_keys.txt` to your computer.

</details>

Copy the file to your computer, it can be safely removed from the SD card afterwards.

## 2. Copy it to a private place

```sh
mkdir -p ~/.config/miidrop
install -m600 aes_keys.txt ~/.config/miidrop/keys
```

Keep the file private, as it holds your console's keys.

## 3. Optional: add the beacon key for hosting

When miidrop hosts, a searching 3DS lists the players in the network from an encrypted list inside each beacon. That list is encrypted with a separate key stored in the console's local wireless system module (NWM). It is not part of `aes_keys.txt`.

If you have that key, add it to the key file as 32 hex digits:

```
udsBeaconKey=00112233445566778899aabbccddeeff
```

miidrop does not ship this key and has no command to extract it yet. Without it:

- joining a waiting console works as normal;
- scanning still finds consoles, but cannot show their player names;
- hosting still runs, but a searching 3DS may not list the host/miidrop.

## 4. Point miidrop to the file

- **Command line:** pass `--keys PATH`, or set `MIIDROP_KEYS=PATH`.
- **Desktop app:** choose the file in **Preferences -> Keys -> Key file**. The row then shows **Ready to join and host**, or **Ready to join; hosting needs 'udsBeaconKey'**.

Next: [[Building and installing|Setup-Installing]]
