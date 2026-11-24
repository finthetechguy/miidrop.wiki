# Building and installing

## 1. Install the build tools

| Distribution | Command |
| --- | --- |
| Arch Linux | `sudo pacman -S rust iw iproute2 python python-gobject gtk4 libadwaita polkit maturin` |
| Debian/Ubuntu | `sudo apt install cargo iw iproute2 python3-gi gir1.2-gtk-4.0 gir1.2-adw-1 policykit-1` then `pip install maturin` in a virtual environment |
| Fedora | `sudo dnf install cargo iw iproute python3-gobject gtk4 libadwaita polkit maturin` |

The GTK, libadwaita, PyGObject and polkit packages are only needed for the desktop app. Check that your distro's Rust is 1.85 or newer with `rustc --version`. If it is older, install Rust with [rustup](https://rustup.rs).

## 2. Clone the source and build

```sh
git clone https://github.com/finthetechguy/miidrop.git
cd miidrop
cargo build --release
```

The command-line tool builds to `target/release/miidrop`.

## 3a. Command line only

Copy the binary somewhere on your `PATH`:

```sh
sudo install -Dm755 target/release/miidrop /usr/bin/miidrop
```

Radio commands need root, or the `CAP_NET_ADMIN` and `CAP_NET_RAW` capabilities. Run them with `sudo`.

## 3b. Desktop app

The app itself runs as your user. When it needs the radio, it launches `miidrop serve` with root rights through polkit. The polkit action allows only `/usr/bin/miidrop`, so install the binary there:

```sh
sudo install -Dm755 target/release/miidrop /usr/bin/miidrop
sudo install -Dm644 app/data/io.github.finthetechguy.Miidrop.policy /usr/share/polkit-1/actions/io.github.finthetechguy.Miidrop.policy
sudo install -Dm644 app/data/io.github.finthetechguy.Miidrop.desktop /usr/share/applications/io.github.finthetechguy.Miidrop.desktop
```

Then install the Python module and the app:

```sh
python3 -m pip install ./crates/miidrop-py ./app
```

If your distro blocks system-wide `pip` installs, use `pip install --user`, `pipx`, or a virtual environment. Make sure the `miidrop-app` command ends up on your `PATH`, since the desktop entry runs it.

For development, the Python module can also be built in place:

```sh
cd crates/miidrop-py
maturin develop --release
```

polkit asks for a sudo password each time the app starts the helper, and remembers it for a short period.

## 4. Check it works

```sh
miidrop --version
sudo miidrop scan -i wlan1
```

Replace `wlan1` with your adapter's interface. With a console waiting for players in Mii Maker nearby, the scan prints one JSON line per console it hears.

Next: [[First transfer with the desktop app|Setup-Desktop-App]] or [[First transfer from the command line|Setup-Command-Line]]
