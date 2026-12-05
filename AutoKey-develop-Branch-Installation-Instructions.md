These instructions run the code in the `develop` branch from a clone, in a Python virtual environment. They are for developers and testers. For a normal install, or to test a tagged beta, see [Installing](https://github.com/autokey/autokey/wiki/Installing).

`develop` works in X11 sessions, and in Wayland sessions on GNOME and KDE Plasma. Other Wayland desktops are not supported. Run `echo $XDG_SESSION_TYPE` to see which kind of session you are in. You need Python 3.10 or later.

If these steps fail on your distribution, open an [issue](https://github.com/autokey/autokey/issues).

## Installing manually from GitHub

You can keep a packaged AutoKey installed, but do not run both at the same time. Both use `~/.config/autokey`, so back it up first:

    cp -a ~/.config/autokey ~/.config/autokey-backup

### 1) Clone the repository

    mkdir -p ~/src
    cd ~/src
    git clone -b develop https://github.com/autokey/autokey

If you do not have `git`, install it with `sudo apt install git` or `sudo dnf install git`.

### 2) Install system prerequisites

**Ubuntu** (24.04 or later), Linux Mint and other Debian-based systems:

    sudo apt update
    sudo apt install make zip build-essential python3-venv
    cd ~/src/autokey
    xargs -a apt-requirements.txt sudo apt install -y

On older releases `apt` may stop because a package in the list does not exist there.

**Fedora:**

    sudo dnf -y group install c-development
    sudo dnf -y install make zip cmake dbus-glib-devel python3-devel cairo-devel gobject-introspection-devel cairo-gobject-devel xclip
    cd ~/src/autokey
    xargs -a rpm-requirements.txt sudo dnf -y install

### 3) Set up Wayland

X11 users can skip this step.

On **GNOME and KDE Plasma**, give your user access to `/dev/uinput`:

    sudo cp ~/src/autokey/config/10-autokey.rules /etc/udev/rules.d/
    sudo usermod -a -G input "$USER"

On **GNOME only**, also build and install the AutoKey Shell extension:

    cd ~/src/autokey/autokey-gnome-extension
    make
    gnome-extensions install --force autokey-gnome-extension@autokey.shell-extension.zip

Then reboot. On GNOME, after logging back in, enable the extension:

    gnome-extensions enable autokey-gnome-extension@autokey

[Wayland setup](https://github.com/autokey/autokey/wiki/Installing#wayland-setup) explains these steps and how to check them.

### 4) Add the menu entry and icons (optional)

Follow [Adding the menu entry and icons yourself](https://github.com/autokey/autokey/wiki/Installing#adding-the-menu-entry-and-icons-yourself), using the commands for running from a clone. The launcher it creates uses the system `python3`, not the virtual environment below.

### 5) Create the virtual environment

    cd ~/src/autokey
    python3 -m venv --system-site-packages .venv
    source .venv/bin/activate
    pip install -r pip-requirements.txt

Your prompt changes to show that the virtual environment is active.

### 6) Run AutoKey

    cd ~/src/autokey/lib
    python3 -m autokey.gtkui -v      # or: python3 -m autokey.qtui -v

When you have finished, quit AutoKey and run `deactivate`.

### 7) Running AutoKey again

    source ~/src/autokey/.venv/bin/activate
    cd ~/src/autokey/lib
    python3 -m autokey.gtkui -v

You can put this in a script:

```bash
#!/bin/bash
if pgrep -f "[p]ython.*autokey" > /dev/null; then
    echo "AutoKey is already running"
    exit 1
fi
cd ~/src/autokey/lib && exec ~/src/autokey/.venv/bin/python3 -m autokey.gtkui "$@"
```

To update to the newest code, run `git pull` in `~/src/autokey`.

### Removing this installation

Quit AutoKey, then delete the clone:

    rm -rf ~/src/autokey

If you added the menu entry and icons:

    find ~/.local/share/applications ~/.local/share/icons -name 'autokey*' -delete

If you set up Wayland **and no other AutoKey installation needs it**:

    gnome-extensions uninstall autokey-gnome-extension@autokey    # GNOME only
    sudo rm /etc/udev/rules.d/10-autokey.rules
    sudo gpasswd -d "$USER" input     # skip if you were in this group before

To go back to your old configuration:

    mv ~/.config/autokey ~/.config/autokey-develop
    mv ~/.config/autokey-backup ~/.config/autokey

## Troubleshooting AutoKey startup problems

### Nothing happens when I start AutoKey

When AutoKey starts, it does not open a window unless this is your very first time running AutoKey, i.e., the ```~/.config/autokey``` directory does not exist.  Instead, it places an "A" icon in the system tray through which its main window and other functions can be accessed.

If you are a GNOME desktop user, your desktop may not have a system tray, and therefore, it will appear that nothing happened when you started AutoKey.  To use AutoKey effectively, you should install a GNOME Shell extension that adds a system tray to your desktop.  One option is the "AppIndicator and KStatusNotifierItem Support by 3v1n0" but there are other choices.  Ubuntu, for example, comes with the "Ubuntu Appindicators" extension already installed, so this isn't a problem there.  Go to [https://extensions.gnome.org](https://extensions.gnome.org) to find, install, and manage GNOME Shell extensions on your desktop.

### AutoKey tells me it can't find my keyboard/mouse

AutoKey on Wayland tries to connect to all of the keyboards and mice attached to the system.  However, it only recognizes devices that have the word "keyboard" or "mouse" in their names, so it may not have recognized your device(s).  You will get a popup error message from AutoKey if it can't recognize at least one keyboard and one mouse:

![popup error message screenshot](https://github.com/user-attachments/assets/c474afaa-dca5-458c-a7db-7e30a56824d2)

As the message says, you should enter the names of the keyboard and mouse devices into the AutoKey configuration file:

First step, you need to find and remember the exact names of the devices you want to add, as they are given in the list provided by the pop-up message.  Then, when you click the "Open" button, you will be placed into an edit session with the AutoKey configuration file.  You need to enter the keyboard and mouse names in the <code>keyboard: []</code> and <code>mouse: []</code> lists as shown in the edit session below:

![edit session](https://github.com/user-attachments/assets/6cbd0f3b-f2da-4606-a8ee-aefa39becc76)

This example demonstrates that the values can be a list of device names enclosed in brackets (<code>[]</code>) or a single device name as a string.  The Logitech K400 is a USB keyboard that isn't always attached to the system, but it is included so that AutoKey will recognize it when it is plugged it in.  AutoKey can recognize new devices when they are plugged into a running system, provided it knows their names, or their names have the words "keyboard" or "mouse" in them, the same as before.

Now, when AutoKey is restarted, messages like these appear in the debug log:
```
2026-02-09 12:44:53,562 DEBUG - autokey.uinput_interface - The following devices are available on this system:
        solaar-keyboard
        Logitech MX Ergo
        HDA Intel PCH Front Headphone
        HDA Intel PCH Line Out CLFE
        HDA Intel PCH Line Out Surround
        HDA Intel PCH Line Out Front
        HDA Intel PCH Line
        HDA NVidia HDMI/DP,pcm=9
        HDA NVidia HDMI/DP,pcm=8
        HDA Intel PCH Front Mic
        HDA Intel PCH Rear Mic
        HDA NVidia HDMI/DP,pcm=7
        HDA NVidia HDMI/DP,pcm=3
        Logitech K270
        Eee PC WMI hotkeys
        PC Speaker
        Power Button
        Power Button
        Sleep Button
2026-02-09 12:44:53,562 DEBUG - autokey.uinput_interface - I grabbed these devices from that list: 
        solaar-keyboard
        Logitech K270
        Logitech MX Ergo
```
AutoKey has recognized and "grabbed" the keyboard and mouse devices.

Once AutoKey is running, the keyboard and mouse device names can be adjusted in AutoKey's Edit ⮞ Preferences dialog.

![keyboard-mouse-dialog](https://github.com/user-attachments/assets/166432d9-7c11-42b3-b687-7d3208e8fe71)

### My hotkey definitions changed after I installed AutoKey for Wayland and I didn't do it

This version of AutoKey works under both X11 and Wayland.  If you switch back and forth between these two environments, the names used for some of the modifier keys used in hotkey combinations can change, and this can mess with your hotkey definitions.  This will eventually get fixed, but it won't be a trivial effort.  For now, the assumption is that most people will stay in either the X11 or Wayland environments and won't switch back and forth, making this a low-priority issue.  If that's an incorrect assumption, let us know with [a bug report](https://github.com/autokey/autokey/issues).