The AutoKey script API includes classes that support simple pop-up dialog boxes that prompt the user for input.  It is also possible to use other GUI toolkits to produce more complex dialogs.  This page provides an example of each option.  The examples are based on a requirement to provide a way to insert emojis into typed text using a pop-up menu.  Since emojis are [part of the Unicode character set](https://unicode.org/emoji/charts/full-emoji-list.html), the scripts output emoji characters using the <code>Ctrl+Alt+uXXXXX</code> keyboard combination.

## Using the Built-in AutoKey Script <code>dialog</code> Class
The Autokey scripting API includes a [dialog class](https://autokey.github.io/api/gtkdialog.html) that can be used to create simple dialogs.  Here, when you select an emoji and click the <code>Ok</code> button, the keystrokes to type the emoji character are output.

<img width="599" height="604" alt="Screenshot of the Emoji Pop-up Dialog Box" src="https://github.com/user-attachments/assets/bc5f9e75-646a-4ca3-a9a4-05234ff87767" />

The AutoKey script: [Emoji List Dialog.py](https://github.com/user-attachments/files/22565816/Emoji.List.Dialog.py)

This script uses the <code>list_menu</code> method of the <code>dialog</code> class.  The class has [other methods available to create other dialog styles](https://autokey.github.io/api/gtkdialog.html).

The <code>dialog</code> class is built on top of the Zenity (Gnome/Gtk) and KDialog (KDE/Qt) applications.  Under the covers, it is making calls to those applications to display these dialogs.

## Using a GUI Toolkit
This emoji toolbar was created using the Python tkinter GUI toolkit.  When you click an emoji button, the keystrokes to type that emoji character are output.

<img width="476" height="202" alt="Screenshot of the Emoji Pop-up Toolbar" src="https://github.com/user-attachments/assets/a8fa0797-eff3-41d3-b370-e901f48fc55d" />

The AutoKey script: [Emoji.Popup.py](https://github.com/user-attachments/files/24724576/Emoji.Popup.py)

Please see the [Python tkinter documentation](https://docs.python.org/3/library/tkinter.html) for details on using tkinter.  There are tons of tutorials and tkinter discussions on the 'net.  Please do a search on any questions that may come up.  There are many other Python GUI toolkits that could be used instead of tkinter.  PyQt, Kivy, wxPython, and pySimpleGUI are some of the more popular.  There are more.

### tkinter GUI Toolkit Prerequisites
* You must be using Python 3.8 or later.  Earlier versions of tkinter did not support unicode character escape codes beyond U+FFFF.  The emoji characters have escape codes larger than that.
* The Python tkinter package must be installed on your system.  On Ubuntu that package is called <code>python3-tk</code> and on Fedora it is <code>python3-tkinter</code>.
* You must have one of the following fonts installed on your system: Noto Color Emoji, Apple Color Emoji, Segoe UI Emoji, Times, Symbola, Aegyptus, Code2000, Code2001, Code2002, Musica, or serif.  The script will select one of these fonts to display the emoji characters on the emoji buttons in the GUI.  If you use a Chrome-based web browser then it is likely that you already have a font from this list installed.  Worst case, you can [download and install the Noto Color Emoji font](https://fonts.google.com/noto/specimen/Noto+Color+Emoji?query=noto+color+emoji) for free from Google.  If you are having font display problems, you can check your <code>${HOME}/.local/share/autokey/autokey.log</code> file for messages concerning the fonts the script found on your system.  Search the log for messages with the "autokey.script" label.