AutoKey shows **"AutoKey System Configuration Needed"** when your account is not yet set up to run it under Wayland (GNOME or KDE Plasma). X11 sessions need none of this.

## What AutoKey needs

1. **Membership of the `input` group**, so AutoKey can read your keyboard and mouse.
2. **Write access to `/dev/uinput`**, so AutoKey can type. A udev rule that ships with AutoKey grants this.
3. **On GNOME only, the AutoKey Shell extension.** It does not need administrator rights.

The `.deb` and `.rpm` packages do most of this when an administrator installs them. `pip` and source installs do not.

> Being in the `input` group is not enough by itself. Without the udev rule, `/dev/uinput` usually belongs to `root` only.

## Setup on your own computer

Run only the steps the popup lists, or all of them if you are not sure.

```bash
# 1. Add yourself to the input group
sudo usermod -a -G input "$(id -un)"

# 2. Install the udev rule (see below for the path), then apply it
sudo cp /path/to/10-autokey.rules /etc/udev/rules.d/
sudo udevadm control --reload
sudo udevadm trigger --sysname-match=uinput
```

| How you installed AutoKey | Where the rule file is |
|---|---|
| `.deb` or `.rpm` package | `/usr/share/autokey/uinput-udev-rule/10-autokey.rules` |
| `pip` in a virtual environment | `<environment>/share/autokey/uinput-udev-rule/10-autokey.rules` |
| `pip install --user` | `~/.local/share/autokey/uinput-udev-rule/10-autokey.rules` |
| Source clone, not installed | `config/10-autokey.rules` in the clone |

On GNOME, also install the extension as your normal user, without `sudo`. For a package install:

```bash
gnome-extensions install --force /usr/share/autokey/gnome-shell-extension/autokey-gnome-extension@autokey.shell-extension.zip
```

For other installs, replace `/usr/share` with your environment's `share` directory. From a source clone, build the zip first with `make -C autokey-gnome-extension`.

Then **reboot**.

### Check the result

```bash
id -nG | grep -w input
test -w /dev/uinput && echo "uinput OK"
```

Both commands should print something.

## If `sudo` does not work for you

On some distributions, including Debian when you set a root password during installation, your account cannot use `sudo`. Pick one of these. All of them need the root password.

### Option A: run the setup as root, once

This changes nothing about who may use `sudo`.

```bash
su -
```

Run the commands above **without** `sudo`. You are now `root`, so type your own user name instead of `$(id -un)`, and give the full path to the rule file:

```bash
usermod -a -G input YOUR_USER_NAME
cp /full/path/to/10-autokey.rules /etc/udev/rules.d/
udevadm control --reload
udevadm trigger --sysname-match=uinput
exit
```

### Option B: give your account full `sudo` rights

Most people who administer their own computer want this.

```bash
su -
usermod -a -G sudo YOUR_USER_NAME    # Debian, Ubuntu, Mint
usermod -a -G wheel YOUR_USER_NAME   # Fedora and related
exit
```

Run only the line for your distribution, then log out and back in.

### Changing the sudo configuration directly

**Never edit `/etc/sudoers` or a file in `/etc/sudoers.d/` with an ordinary editor.** A syntax error can leave you unable to use `sudo` at all. Use `visudo`, which checks the file before saving it:

```bash
su -
visudo -f /etc/sudoers.d/autokey-setup
```

Add your line, then **save and exit** the editor that `visudo` opens (in `nano`: Ctrl+O, Enter, Ctrl+X). If `visudo` reports an error, press `e` to fix it. Do not force it to save.

## Shared or managed computers

**Nobody needs `sudo` to run AutoKey.** The setup is a one-time job, so the simplest and safest arrangement is for an administrator to do it:

- install the udev rule once per computer;
- run `usermod -a -G input USER_NAME` for each person who uses AutoKey;
- reboot.

Before you do, be aware of what this grants:

- Any program run by a member of the `input` group can read everything typed and clicked on that computer, including by other people who use it while that program is running. Add only people who need AutoKey.
- The udev rule also lets whoever is logged in at the computer create virtual keyboards and mice through `/dev/uinput`.

### Limited `sudo` rights for the setup

If a user must run the setup themselves, an administrator can allow just these commands. With `visudo -f /etc/sudoers.d/autokey-setup`, add (replacing `alice` in both places):

```
alice ALL=(root) /usr/sbin/usermod -a -G input alice, \
                 /usr/bin/udevadm control --reload, \
                 /usr/bin/udevadm trigger --sysname-match=uinput
```

These paths are for Debian, Ubuntu and Mint. On other distributions, check them with `command -v usermod udevadm` as root.

The administrator still copies the rule file. **Do not** allow a user to copy files into `/etc/udev/rules.d/`, or to run `cp`, `usermod` or `udevadm` with other arguments: any of these can be used to gain full root access.

To limit these rights to the setup period, delete the file afterwards (as root):

```bash
rm /etc/sudoers.d/autokey-setup
```

## Still not working?

Run `autokey-gtk --verbose` or `autokey-qt --verbose` and look for lines starting `waylandChecks()`. They say which check failed. Then ask in one of the [community channels](https://github.com/autokey/autokey/wiki/Community), or add what you learned about your distribution to this page.
