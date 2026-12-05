> **This page is for AutoKey 0.97.0 and later.** Instructions for 0.96.0 and earlier are on [Installing (0.96 and earlier)](https://github.com/autokey/autokey/wiki/Previous-Installing-0.96). The full documentation is at [autokey.github.io](https://autokey.github.io/).

# Contents

* [Before you start](#before-you-start)
* [Package Manager Installation](#package-manager-installation)
  * [Debian, Ubuntu and Linux Mint](#debian-ubuntu-and-linux-mint)
  * [Arch Linux](#arch-linux)
  * [Gentoo Linux](#gentoo-linux)
* [`pip` Installation](#pip-installation)
* [Zero Installation Method](#zero-installation-method)
* [Adding the menu entry and icons yourself](#adding-the-menu-entry-and-icons-yourself)
* [Wayland setup](#wayland-setup)
* [Clipboard tools](#clipboard-tools)
* [Dependencies](#dependencies)
* [Running AutoKey](#running-autokey)
* [Checking that it works](#checking-that-it-works)
* [Troubleshooting installation](#troubleshooting-installation)
* [Upgrading and uninstalling](#upgrading-and-uninstalling)

# Before you start

AutoKey runs on Linux, in an X11 session or in a Wayland session on GNOME or KDE Plasma.

**Which front end?** There are two graphical front ends that do the same job. You can install both.

* `autokey-gtk` suits GTK desktops such as GNOME, MATE, Cinnamon and Unity.
* `autokey-qt` suits Qt desktops such as KDE Plasma.

**Which session?** Run `echo $XDG_SESSION_TYPE`. The answer is `x11` or `wayland`.

| Session | Support in 0.97.0 |
|---|---|
| X11 (any desktop) | Supported. No extra setup beyond installing the packages. |
| Wayland on GNOME | Supported. Needs access to `/dev/uinput`, membership of the `input` group, and the AutoKey GNOME Shell extension. See [Wayland setup](#wayland-setup). |
| Wayland on KDE Plasma | Supported. Needs access to `/dev/uinput` and membership of the `input` group. No extension is needed. See [Wayland setup](#wayland-setup). |
| Wayland on any other desktop | Not supported. AutoKey shows an "Unsupported Desktop Environment" message and stops. Use an X11 session on that desktop instead. |

**Requirements.** Python 3.10 or later. For clipboard features, `xclip` or `wl-clipboard` (see [Clipboard tools](#clipboard-tools)).

**Back up first if you are upgrading.** AutoKey keeps your phrases, scripts and settings in `~/.config/autokey`. Copy it before installing a new version, and remove any old installation first (quit AutoKey and check that its tray icon is gone):

    cp -a ~/.config/autokey ~/.config/autokey-backup

| Method | Best for | Does the Wayland setup for you? |
|---|---|---|
| [`.deb` packages](#debian-ubuntu-and-linux-mint) | Debian, Ubuntu, Linux Mint and derivatives | Mostly (see below) |
| [`pip`](#pip-installation) | Other distributions, or trying a newer version | No, follow [Wayland setup](#wayland-setup) |
| [From source](#zero-installation-method) | Developers and testers | No, follow [Wayland setup](#wayland-setup) |

Distribution packages, where your distribution ships AutoKey, are the easiest choice, but they can lag behind. The [Current Linux distributions shipping AutoKey](https://github.com/autokey/autokey/wiki/Current-Linux-distributions-shipping-AutoKey) page shows what each distribution has.

# Package Manager Installation

## Debian, Ubuntu and Linux Mint

1. Download the packages from the [releases](https://github.com/autokey/autokey/releases/) page: `autokey-common` plus `autokey-gtk` and/or `autokey-qt`.
2. Install them together, from the directory where you saved them, so that the package manager can pull in the dependencies:

       sudo apt-get install ./autokey-common_*.deb ./autokey-gtk_*.deb

   Use `./autokey-qt_*.deb` as well, or instead, for the Qt front end. The Qt front end also needs the `kdialog` program. KDE Plasma includes it; on any other desktop run `sudo apt-get install kdialog`, or AutoKey shows an error about the missing program when it starts.

The project's continuous-integration tests build these packages and install them on Ubuntu 24.04 and 26.04 before each release, so those are the releases known to work. The packages install `xclip` and the other dependencies for you.

Building your own packages is described on the [Packaging](https://github.com/autokey/autokey/wiki/Packaging) page.

**What the installer does for Wayland.** When you install with `sudo`, the `autokey-common` package:

* copies a udev rule to `/etc/udev/rules.d/10-autokey.rules` so your session can use `/dev/uinput`;
* adds the user who ran `sudo` to the `input` group;
* installs the GNOME Shell extension if GNOME is present. The extension stays switched off until you log in again. AutoKey switches it on the first time it starts.

If you installed some other way (for example as root without `sudo`), the installer prints the two commands you need instead. In every case you must **reboot** before AutoKey can use the new group membership and the new `/dev/uinput` permissions. Logging out and back in is not enough on a fresh system.

## Arch Linux

Up to date packages for both the [GTK](https://aur.archlinux.org/packages/autokey-gtk) and [Qt](https://aur.archlinux.org/packages/autokey-qt) versions are available in the Arch User Repository.

If you wish to install manually, use the dependencies specified in the AUR as a reference for what has to be installed.

Errors with Qt plugins may be solved by updating the Qt plugin path: `export QT_PLUGIN_PATH=/usr/lib/qt/plugins`

## Gentoo Linux

There is an ebuild for AutoKey in the [GURU community repository](https://wiki.gentoo.org/wiki/Project:GURU) (as of 2026-03-09; it may not yet carry 0.97.0).

First, add the GURU repository to your system:
```bash
# Install eselect-repository, for easily managing repositories/overlays:
emerge --ask --verbose app-eselect/eselect-repository

# Activate the GURU repository/overlay:
eselect repository enable guru

# Sync the GURU repository/overlay:
emaint sync --repo guru
```

Packages in GURU are always `~arch`-ed, so add an accept keyword rule:
```bash
echo 'x11-apps/autokey ~amd64' > /etc/portage/package.accept_keywords/autokey
```

AutoKey is available with either a GTK or a Qt5 UI. Choose one:
```bash
echo 'x11-apps/autokey gtk' > /etc/portage/package.use/autokey

# OR

echo 'x11-apps/autokey qt5' > /etc/portage/package.use/autokey
```

Finally, install the package:
```bash
emerge --ask --verbose x11-apps/autokey
```

# `pip` Installation

Use this method if your distribution does not ship a current AutoKey. You need Python 3.10 or later.

Install the system libraries first. On Debian and Ubuntu:

    sudo apt-get install python3-dbus python3-pydbus python3-gi python3-evdev \
        python3-pyudev python3-xlib python3-pyinotify libmagic1 xclip wmctrl \
        xautomation imagemagick

For the GTK front end add `gir1.2-gtk-3.0 gir1.2-gtksource-3.0 gir1.2-notify-0.7 gir1.2-ayatanaappindicator3-0.1 zenity`. For the Qt front end add `python3-pyqt5 python3-pyqt5.qsci python3-pyqt5.qtsvg kdialog`. On other distributions install the packages that provide the same libraries; the full list is in `pip-requirements.txt` in the source tree.

Prefer your distribution's packages for `dbus-python` and the GTK and Qt bindings. Installing `dbus-python` from PyPI needs a C compiler and the D-Bus headers, and it _shadows_ the system copy, including any plugins in it, which can break other software.

Modern distributions stop `pip` from installing into the system Python, and AutoKey needs the system's GTK, Qt and D-Bus bindings, so use a virtual environment that can see the system packages:

    python3 -m venv --system-site-packages ~/autokey-venv
    ~/autokey-venv/bin/pip install "autokey[GTK]"

Use `"autokey[QT]"` for the Qt front end, or `"autokey[GTK,QT]"` for both. To install a beta release, add `--pre`. Start it with `~/autokey-venv/bin/autokey-gtk` or `~/autokey-venv/bin/autokey-qt`.

`pip` does not do the Wayland setup, and it does not install the udev rule into `/etc/udev/rules.d/`. If you use Wayland, follow [Wayland setup](#wayland-setup) next.

## Zero-installation Method

AutoKey can be run directly from a cloned repository as long as its dependencies are already on your system. This is useful for trying out a new version without removing the current installation, and for developers and testers.

**Beta testers:** clone from the release tag, not from `develop`, so that everyone testing a beta runs the same code and bug reports can name the exact version. The tag for the first 0.97.0 beta is `v0.97.0-beta.0`; find newer tags on the [releases](https://github.com/autokey/autokey/releases/) page. **Developers:** use the `develop` branch for the newest code.

1. Install the [dependencies](#dependencies) manually, or install AutoKey [from your package manager](#package-manager-installation) to get them.
2. Clone AutoKey and check out the tag (or `develop`):
   ```bash
   git clone https://github.com/autokey/autokey.git
   cd autokey
   git checkout v0.97.0-beta.0
   ```
3. Run it from the `lib` directory. The **GTK UI** is likely to work best on GNOME and the **Qt UI** on KDE:
   ```bash
   cd lib
   python3 -m autokey.gtkui      # or: python3 -m autokey.qtui
   python3 -m autokey.gtkui -c   # same, with the main window open
   ```
4. When you are finished, close AutoKey normally. If you were only testing, you can delete the cloned `autokey` directory.

To install the clone with `pip` instead, use the virtual environment above and run `~/autokey-venv/bin/pip install ".[GTK]"` (or `".[QT]"`) from the clone. On GNOME this also builds the Shell extension's zip file if `make` and `zip` are available. The Debian packages can be built from a clone with `debian/build.sh`.

## Adding the menu entry and icons yourself

The `.deb` packages put AutoKey's menu entry and icons in place for you. A `pip` install into a virtual environment, a run from a clone, or `setup.py install` (not recommended) may leave them where your desktop does not look. Copy them into your own `~/.local/share` folder. No `sudo` is needed.

**If you installed with `pip` or `setup.py install`**, set `SHARE` to the installed `share` folder, using **one** of these:

```bash
SHARE=~/autokey-venv/share                                                # pip, virtual environment
SHARE=$(echo /usr/local/lib/python3*/dist-packages/autokey-*.egg/share)   # setup.py install
```

Then copy the files:

```bash
mkdir -p ~/.local/share
cp -r "$SHARE/icons" "$SHARE/applications" ~/.local/share/
```

For a virtual environment, also point the menu entries at it:

```bash
sed -i "s|^Exec=autokey|Exec=$HOME/autokey-venv/bin/autokey|" ~/.local/share/applications/autokey-*.desktop
```

**If you run from a clone**, run these from the top of the clone. For the Qt front end, replace `gtk` with `qt` in the last two commands.

```bash
D=~/.local/share
I=$D/icons
mkdir -p $D/applications $I/hicolor/scalable/apps $I/hicolor/96x96/apps $I/Humanity/scalable/apps $I/ubuntu-mono-dark/apps/48 $I/ubuntu-mono-light/apps/48
cp config/*.svg $I/hicolor/scalable/apps/
cp config/autokey.png $I/hicolor/96x96/apps/
cp config/Humanity/*.svg $I/Humanity/scalable/apps/
cp config/ubuntu-mono-dark/*.svg $I/ubuntu-mono-dark/apps/48/
cp config/ubuntu-mono-light/*.svg $I/ubuntu-mono-light/apps/48/
cp config/autokey-gtk.desktop $D/applications/
sed -i "s|^Exec=.*|Exec=python3 -m autokey.gtkui -c\nPath=$PWD/lib|" $D/applications/autokey-gtk.desktop
```

If AutoKey does not appear in the menu, or the icons are missing, log out and back in.

**Before you switch to a package install**, remove these copies, because files in your home folder take priority over the packaged ones:

```bash
find ~/.local/share/applications ~/.local/share/icons -name 'autokey*' -delete
```

# Wayland setup

Do this once, on GNOME or KDE Plasma, if you did not install the `.deb` packages with `sudo` or if the installer told you to. X11 users can skip this section. The same steps, with the explanation behind the "AutoKey System Configuration Needed" popup, are on [Wayland Setup and Permissions](https://github.com/autokey/autokey/wiki/Wayland-Setup-and-Permissions).

AutoKey reads your keyboard and mouse directly and types through a virtual keyboard it creates with `uinput`. That needs three things.

1. **Permission to use `/dev/uinput`.** Create the udev rule that AutoKey ships:

       echo 'KERNEL=="uinput", SUBSYSTEM=="misc", OPTIONS+="static_node=uinput", TAG+="uaccess", GROUP="input", MODE="0660"' \
           | sudo tee /etc/udev/rules.d/10-autokey.rules
       sudo udevadm control --reload
       sudo udevadm trigger --sysname-match=uinput

2. **Membership of the `input` group.**

       sudo usermod -a -G input "$USER"

3. **On GNOME only, the AutoKey Shell extension.** AutoKey uses it to learn about windows. If you installed with `pip`, the extension's zip file is under `share/autokey/gnome-shell-extension/` inside the environment you installed into. From a source clone you can build it with `make -C autokey-gnome-extension`. Install and enable it:

       gnome-extensions install --force autokey-gnome-extension@autokey.shell-extension.zip
       gnome-extensions enable autokey-gnome-extension@autokey

   The extension supports GNOME Shell 40 and later. KDE Plasma needs no extension: AutoKey talks to KWin directly.

Then **reboot**. A logout alone can leave `/dev/uinput` unwritable on a system where the `uinput` module is not loaded yet. After logging in again, check that both of these succeed:

    id -nG | grep -w input
    ls -l /dev/uinput

`ls` should show group `input` and mode `crw-rw----` (a trailing `+` is fine). Being in the `input` group does nothing by itself: if `/dev/uinput` still belongs to `root` with mode `crw-------`, the udev rule is missing or has not been applied yet.

If the setup is incomplete when you start AutoKey, it shows a dialog titled "AutoKey System Configuration Needed" with the commands for your desktop. On an unsupported Wayland desktop it shows "Unsupported Desktop Environment" instead.

# Clipboard tools

AutoKey pastes phrases through the clipboard by default, and the scripting clipboard API uses the same machinery. It needs one of these programs:

* `xclip`, which works on X11 and also on GNOME and KDE Wayland (through XWayland); or
* `wl-clipboard` (`wl-copy` and `wl-paste`), on Wayland.

You need only one. The `.deb` packages install `xclip`. If AutoKey finds neither on Wayland it logs a warning at startup, and clipboard actions fail until you install one: a script's call to `clipboard.get_clipboard()`, `clipboard.fill_clipboard()` or the matching selection functions raises a `PyperclipException` naming the missing programs, and a phrase that pastes through the clipboard does not get pasted. Look for the error in the log view or `autokey.log`.

# Dependencies

AutoKey 0.97.0 needs **Python 3.10 or later** and, regardless of the front end:

* [dbus-python](https://www.freedesktop.org/wiki/Software/DBusBindings/#python) \[[PyPI](https://pypi.org/project/dbus-python/)\] and [pydbus](https://pypi.org/project/pydbus/): install from your distribution.
* [pyinotify](https://github.com/seb-m/pyinotify) \[[PyPI](https://pypi.org/project/pyinotify/)\]
* [python-xlib](https://github.com/python-xlib/python-xlib) \[[PyPI](https://pypi.org/project/python-xlib/)\]
* [python-magic](https://pypi.org/project/python-magic/) (needs the `libmagic1` system library)
* [pyperclip](https://pypi.org/project/pyperclip/) (the clipboard layer; needs `xclip` or `wl-clipboard`, see above)
* [evdev](https://pypi.org/project/evdev/) and [pyudev](https://pypi.org/project/pyudev/): used for the Wayland input interface
* [packaging](https://github.com/pypa/packaging) \[[PyPI](https://pypi.org/project/packaging/)\] (needed when working from a clone)
* `pyasyncore`, only on Python 3.12 and later (the standard library module was removed)
* `wmctrl`, `xautomation` and `imagemagick` command-line tools, used by the scripting API's window and screen functions on X11

The GTK front end additionally needs:

| Package | Notes |
|---|---|
| PyGObject (GObject Introspection) | Install from your distribution |
| GTK 3 | Loaded at runtime through GObject Introspection |
| GtkSourceView 3 | Loaded at runtime through GObject Introspection |
| libayatana-appindicator (or libappindicator) | Tray icon; loaded at runtime through GObject Introspection |
| libnotify | Loaded at runtime through GObject Introspection |
| `zenity` | Used for the dialog windows in the scripting API |

The Qt front end additionally needs:

| Package | Notes |
|---|---|
| PyQt5 | Prefer your distribution's package. Some distributions split PyQt5 into modules; if so you also need the SVG module (`python3-pyqt5.qtsvg` on Debian and Ubuntu) |
| PyQt5-QScintilla2 | `python3-pyqt5.qsci` on Debian and Ubuntu. Arch-based distributions may need `qscintilla-qt5` and `python-qscintilla-qt5` |
| `kdialog` | Used for the dialog windows in the scripting API |
| `pyrcc5` | Optional, install-time only (`pyqt5-dev-tools` on Debian and Ubuntu) |

For Arch Linux, the [AUR package](https://aur.archlinux.org/packages/autokey-gtk) lists all dependencies with their Arch names.

# Running AutoKey

If you installed with a package manager, the launcher is already in your `PATH`. Start AutoKey from your application launcher (on Ubuntu, press the Super key and type `autokey`), or from a terminal:

    autokey-gtk
    autokey-qt

If you installed with `pip` into a virtual environment, run it by its full path, for example `~/autokey-venv/bin/autokey-gtk`, or add `~/autokey-venv/bin` to your `PATH`. If you used `pip install --user`, the launcher is in `~/.local/bin`, which you can add to your `PATH` temporarily with `PATH="$HOME/.local/bin:$PATH"`.

# Checking that it works

1. Start AutoKey. On Wayland, check that the "System Configuration Needed" dialog did not appear.
2. A tray icon appears. In the Qt front end, click it to open the main window. In the GTK front end, click the icon and choose **Show Main Window**. If you turned the icon off, the default shortcut `<super>+k` opens the window.
3. Create a test phrase: choose **My Phrases**, add a phrase with the text `it works` and the abbreviation `tst`, then save it with `<ctrl>+s`.
4. Open a text editor, type `tst` followed by a space, and the text expands.

If nothing happens, run AutoKey from a terminal with verbose logging and read the log:

    autokey-gtk --verbose
    less ~/.local/share/autokey/autokey.log

On Wayland, the first lines of the log say what the setup check found, for example whether you are in the `input` group and whether `/dev/uinput` is writable.

# Troubleshooting installation

| What you see | What to do |
|---|---|
| "AutoKey System Configuration Needed" dialog | Follow [Wayland setup](#wayland-setup), then reboot. Check that `id -nG` lists `input`, `ls -l /dev/uinput` shows group `input`, and `test -w /dev/uinput && echo ok` prints `ok`. |
| "Unsupported Desktop Environment" dialog | Your Wayland desktop is not GNOME or KDE Plasma. Log in to an X11 session instead. |
| Clipboard phrases do nothing, and the log warns about `xclip` | Install `xclip` or `wl-clipboard`. |
| On GNOME, window features fail | Run `gnome-extensions info autokey-gnome-extension@autokey` and check that it says `Enabled: Yes`. Log out and in after installing it. |
| `pip` refuses with "externally-managed-environment" | Use the virtual environment shown in [`pip` Installation](#pip-installation). |
| `apt` or `dpkg` reports missing dependencies | Install with `sudo apt-get install ./file.deb` as shown above, or run `sudo apt install -f` after `dpkg -i`. |

For other problems see [Troubleshooting](https://github.com/autokey/autokey/wiki/Troubleshooting), and report bugs on the [issue tracker](https://github.com/autokey/autokey/issues) with the verbose log attached.

# Upgrading and uninstalling

AutoKey upgrades your configuration automatically the first time a newer version starts, which is one reason the backup above is worth making. To uninstall a `.deb` installation:

    sudo apt-get remove autokey-common autokey-gtk autokey-qt

Removing the packages also removes the udev rule. Your configuration in `~/.config/autokey` is left in place.

---

November 2011. Original author, Keith W. Daniels. Edited by Joseph Pollock, troxor, ersanchez and Thomas Hess.