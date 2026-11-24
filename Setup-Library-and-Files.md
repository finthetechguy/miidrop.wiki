# Miis, the library and files

## How Miis are kept

The desktop app keeps Miis in a library folder, `~/.local/share/miidrop/library` by default. Each Mii is one `.cfsd` file: the plain 96-byte Mii record, the same form miidrop sends and receives. A new file is named after the Mii's ID, for example `90a1b2c3.cfsd`. If another file already has that name, `-2`, `-3` and so on are added. Saving the same Mii twice keeps one file.

The app's settings are kept in `~/.config/miidrop/settings.json`.

## File forms miidrop reads

| Size | Form | Needs the key file |
| --- | --- | --- |
| 96 bytes | Plain Mii record (`.cfsd`) | No |
| 92 bytes | Stored record, as kept in a Mii database, without padding and CRC | No |
| 112 bytes | Wrapped record, encrypted as it travels | Yes |
| Other | 512-byte container as sent over the air | Yes |

The layouts are on [Mii Records](Protocol-Mii-Records) and [Containers](Protocol-Containers).

## Library page

The **Library** page lists every Mii in the folder, sorted by name. A Mii a console would refuse is marked with a warning. Select a Mii to see its details: name, creator, birthday, colour, sharing flags, every appearance field, and the result of the check a receiving console applies.

From the details you can:

- **Send** it, while connected to a console that is ready;
- **Export…** it as a `.cfsd` file;
- **Delete** it from the folder.

### Importing

Choose **Import…** (or the **+** button) and pick one or more files. Any form in the table above is accepted. Wrapped records and containers are decrypted with the key file from **Preferences**.

On the command line:

```sh
# Show a Mii, with any reason a console would refuse it
miidrop info mii.cfsd

# Turn a container or wrapped record into a plain .cfsd
miidrop --keys aes_keys.txt unwrap capture.bin mii.cfsd

# Make a container ready to send, as a 3DS writes it
miidrop --keys aes_keys.txt wrap mii.cfsd mii.container --container
```

## Pictures

Pictures are off by default. When turned on in **Preferences -> Pictures**, each Mii's data is sent to the picture server to render it. The default server is [mii-unsecure.ariankordi.net](https://mii-unsecure.ariankordi.net), a Mii Renderer (REAL) instance. The server address can be changed to your own instance.

Pictures are cached in `~/.cache/miidrop/pictures`. While a picture loads, or when the server cannot be reached, the Mii's initials are shown instead.

```mermaid
flowchart LR
    C1[3DS or Wii U] <-->|Mii Maker local transfer| M[miidrop]
    M -->|save| L[(Library folder<br/>.cfsd files)]
    F[Files: record, wrapped,<br/>container] -->|import| L
    L -->|export| F2[.cfsd file]
    L -->|send| M
    L -.->|optional| R[Picture server]
```

Next: [[Troubleshooting|Setup-Troubleshooting]]
