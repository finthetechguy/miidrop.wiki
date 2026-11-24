# miidrop

miidrop lets a Linux computer send and receive Miis with a Nintendo 3DS or Wii U, using Mii Maker's local wireless transfer. It joins or hosts a Mii Maker session directly over local wireless (UDS), so no homebrew is needed on the console. Miis it receives are kept in a library you can browse, import into and export from.

miidrop has four parts:

| Part | What it is |
| --- | --- |
| `miidrop` library | Rust crate that implements Nintendo local wireless (UDS), the Mii Maker exchange, Mii records and their protection. It has no Linux specific code of its own outside the radio backend. |
| `miidrop` command | Linux command-line tool for scanning, sending, receiving, reading and wrapping Mii files. |
| Python module | Bindings to the library, used by the desktop app. |
| Desktop app | GTK 4 and libadwaita app. Runs as your user and starts `miidrop serve` through polkit when it requires the radio. |

## Wiki contents

### How to set up

1. [[Overview and requirements|Setup-Overview]]
2. [[Choosing a Wi-Fi adapter|Setup-Wireless-Adapter]]
3. [[Making the key file|Setup-Key-File]]
4. [[Building and installing|Setup-Installing]]
5. [[First transfer with the desktop app|Setup-Desktop-App]]
6. [[First transfer from the command line|Setup-Command-Line]]
7. [[Miis, the library and files|Setup-Library-and-Files]]
8. [[Troubleshooting|Setup-Troubleshooting]]

### Protocol

How Mii Maker's local transfer works in-depth and how miidrop implements it. Start at [[Protocol overview|Protocol-Overview]].
