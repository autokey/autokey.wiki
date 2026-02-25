**WARNING: This is a draft document.  These instructions do not work at present.**

Development of a new version of AutoKey that supports both the X11 and Wayland desktop protocols is underway in the "develop" branch of this repository.  These are the instructions for the manual installation of that branch's code for testing purposes.  

This version of AutoKey can be used on any desktop that uses the X11 protocol.  On Wayland systems, however, the current development code only works with the GNOME desktop.  AutoKey relies on a custom GNOME Shell extension to interact with desktop windows.  There is no similar support (yet) for KDE or other desktop environments.

AutoKey examines the XDG_SESSION_TYPE environment variable to determine the environment it's running in and will alert you if it is run in an unsupported environment.

## Installing manually from GitHub

It is possible to install the AutoKey for Wayland code locally and run that code in a Python virtual environment.  This is useful if you are a developer who wants to work with the code, or if you're on a system for which there is no installation package available.

Some attempts to install AutoKey for Wayland using this procedure have revealed that software dependencies across different Linux distributions vary to the extent that they can break the procedure.  If this happens to you, open an issue here and I'll try to help you troubleshoot the problem.  On the system where this happened to me, I was still able to successfully install AutoKey using the installation packages.

If you already have a "production" instance of AutoKey installed on your system using a distribution package, you do not need to remove it.  The instance you are about to install manually will not interfere with your "production" installation, as long as you don't try to run them both at the same time.  To be safe, you should back up the contents of your current AutoKey configuration directory before you start.  A command like this would do the trick:
```
    cp -r ~/.config/autokey ~/.config/autokey-backup
```
If things go horribly wrong, you can always move the backup back into place and return to using your "production" instance.
### 1) Clone the AutoKey for Wayland repository locally
The following commands will download the AutoKey for Wayland code into the <code>${HOME}/src/autokey-wayland</code> directory on your system:
```
    mkdir -p ~/src
    cd ~/src
    git clone -b develop https://github.com/autokey/autokey
```
If your system says that it does not have the <code>git</code> command, then do:

* On Ubuntu:
```
        sudo apt install git
```
* On Fedora:
```
        sudo dnf install git
```
### 2) Install system prerequisites
#### 2a) Installing Ubuntu system prereqs:
```
    sudo apt update
    sudo apt install make build-essential libcairo2-dev python3-venv gnome-shell-extension-manager -y
    cd ~/src/autokey
    xargs -a apt-requirements.txt sudo apt install -y
```
#### 2b) Installing Fedora system prereqs:
```
    sudo dnf -y group install c-development
    sudo dnf -y install make cmake dbus-glib-devel python3-devel cairo-devel gobject-introspection-devel cairo-gobject-devel
    cd ~/src/autokey
    xargs -a rpm-requirements.txt sudo dnf -y install
```
### 3) Configure your system to run AutoKey
**NOTE** If you are installing AutoKey just for X11 and you don't need Wayland support, you can skip all of step 3 and jump down to step 4, "Installing the AutoKey icons".
#### 3.1) Install the autokey-gnome-extension@autokey Gnome Shell extension
Enter these three commands to build and install AutoKey's Gnome Shell extension:
```
    cd ~/src/autokey-wayland/autokey-gnome-extension
    make
    gnome-extensions install autokey-gnome-extension@autokey.shell-extension.zip
```
#### 3.2) Make system configuration changes to enable the use of the uinput interface
Copy in a new udev rules file that gives members of the "input" user group write access to the /dev/uinput kernel device:
```
    sudo cp ~/src/autokey/config/10-autokey.rules /etc/udev/rules.d/
```
#### 3.3) Add your userid to the "input" user group
Enter this command:
```
    sudo usermod -a -G input $(id -un)
```
#### 3.4) Reboot
In order for the previous three changes to come into effect you must reboot:
```
    sudo shutdown -r now
```
#### 3.5) Enable the Gnome Shell extension for your userid
After you've logged back in, enter this command:
```
    gnome-extensions enable autokey-gnome-extension@autokey 
```
### 4) Install the AutoKey icons
If you have a "production" instance of AutoKey, these icons may already be installed.  If you don't already have them, these commands will put them in place:
```
    mkdir ~/.local/share/icons   #  You may already have this directory
    cd ~/src/autokey/config
    cp -vr *.png *.svg Humanity ubuntu-mono-* ~/.local/share/icons/
```
### 5) Install AutoKey in a Python virtual environment
Using a virtual environment is highly recommended as doing so ensures that the modules installed to support AutoKey do not interfere with your system's regular Python environment.
#### 5.1) Create the virtual environment
```
    cd ~/src/autokey
    python3 -m venv --system-site-packages .venv
    source .venv/bin/activate
```
The virtual environment has been created in the ~/src/autokey/.venv directory and it has been activated.  Notice that your command prompt has been changed to indicate that you are now in the virtual environment.
#### 5.2) Install prerequisite Python modules for AutoKey into the virtual environment
```
    pip install packaging pyasyncore evdev
    pip install -r pip-requirements.txt
```
### 6) Run AutoKey from the virtual environment
```
    cd ~/src/autokey/lib
    python3 -m autokey.gtkui -v
```
### 7) Exiting the virtual environment when you are finished with AutoKey

After you terminate AutoKey, the virtual environment can be deactivated by entering:
```
    deactivate
```
Your command prompt will return to normal to signal that you've left the virtual environment.
### 8) Running AutoKey again
Run AutoKey with these commands:
```
    source ~/src/autokey/.venv/bin/activate
    cd ~/src/autokey/lib
    python3 -m autokey.gtkui -v
    deactivate
```
You could put these commands into a startup script if you wanted to.  Here's mine:
```
    #  Run AutoKey from source

    #  Check to see if AutoKey is already running
    if ps -ef | grep -iq "[p]ython.*autokey"; then
      echo "AutoKey is already running"
      exit 1
    fi

    source ~/src/autokey/.venv/bin/activate
    cd ~/src/autokey-wayland/lib
    python -m autokey.gtkui $@
    deactivate
```
### Cleaning up after ourselves
To completely remove a manual installation of Autokey for Wayland:
```
    #  If you installed the AutoKey icon files in ~/.local/share/icons, then:
    find ~/.local/share/icons -iwholename \*/autokey\* -delete

    rm -fr ~/src/autokey
    gnome-extensions uninstall autokey-gnome-extension-autokey@autokey
    sudo rm /etc/udev/rules.d/10-autokey.rules
    sudo usermod -r -G input $(id -un)
    mv ~/.config/autokey-backup ~/.config/autokey
    sudo shutdown -r now
```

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