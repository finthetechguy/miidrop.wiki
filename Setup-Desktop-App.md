# First transfer with the desktop app

Open **Miidrop** from your app menu, or run `miidrop-app`.

The window has two pages: **Connect** and **Library**.

## 1. Preferences

Open the main menu and choose **Preferences**.

| Setting | What to set |
| --- | --- |
| Keys -> Key file | The key file from [[Making the key file|Setup-Key-File]]. |
| Library -> Folder | Where Miis are kept. The default is `~/.local/share/miidrop/library`. |
| Pictures -> Show pictures of Miis | Off by default. See [[pictures|Setup-Library-and-Files#pictures]]. |
| Pictures -> Server | The picture server to use when pictures are on. |
| Connection -> Name shown to consoles | Up to 10 characters. The console shows this name for the computer. The default is `miidrop`. |

## 2. Choose a card

On the **Connect** page, under **Wireless card**, choose your adapter. Make sure it supports active monitor mode. Cards that are connected to a network are marked **(connected)**. Wi-Fi on that card stops while miidrop uses it.

## 3. Connect to a console

There are two ways to connect. Pick the one that matches what the console does.

### Join a waiting console

1. On the console, open Mii Maker and choose **Wait for Players** (on a Wii U, start the transfer from the Wii U).
2. In miidrop, choose **Join**. Enter your password if asked.

To pick one console out of several, choose **Scan** under **Nearby consoles** first, then **Join** on its row. A console that already has a player is shown as **Busy**.

### Host for a searching console

1. In miidrop, choose **Host**. Enter your password if asked.
2. On the 3DS, open Mii Maker and choose **Search for Players**, then pick this computer by its name.

Hosting needs `udsBeaconKey` in the key file, or the 3DS will list no players. See [[Making the key file|Setup-Key-File]].

While miidrop is looking or waiting, choose **Cancel** to stop.

## 4. Send and receive

Once connected, the page shows **Connected to *console***. Confirm on the console, then wait until **Send a Mii** shows **Ready**.

- **Send:** choose **Choose…** and pick a Mii from your library. A Mii a console would refuse is marked with a warning and is not sent. The status shows when the console is receiving, and whether it saved or refused the Mii.
- **Receive:** send a Mii from the console. It appears under **Received**. Select it to see its details, then choose **Save** to add it to the library, or discard it.

Choose **Disconnect** when you are done. Miis you have not saved yet stay listed after the console leaves, until you save or discard them.

Next: [[Miis, the library and files|Setup-Library-and-Files]]
