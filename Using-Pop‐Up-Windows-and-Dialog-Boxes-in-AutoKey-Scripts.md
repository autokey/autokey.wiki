# Using Pop-Up Windows and Dialog Boxes in AutoKey Scripts

The AutoKey script API includes classes that support simple pop-up dialog boxes that prompt the user for input.  It is also possible to use other GUI toolkits to produce more complex dialogs.  This page provides an example of each option.  The examples are based on a requirement to provide a way to insert emojis into typed text using a pop-up menu.  Since emojis are [part of the Unicode character set](https://unicode.org/emoji/charts/full-emoji-list.html), the scripts will output emoji characters using the <code>Ctrl+Alt+uXXXXX</code> keyboard combination.

## Using the Built-in AutoKey Script <code>dialog</code> Class
The Autokey scripting API includes a [dialog class](https://autokey.github.io/api/gtkdialog.html) that can be used to create simple dialogs.  Here, when you select an emoji and click the <codeOk</code> button, the keystrokes to type the emoji charcater are output.

The code:

The dialog class is built on top of the Zenity application.  Under the covers it is making calls to that application to display the dialogs.

## Using a GUI Toolkit
This emoji toolbar was created using the Python tkinter GUI toolkit.  When you click an emoji button, the keystrokes to type that emoji character are output.

The code:

### tkinter GUI Toolkit Prerequisites
* You must be using Python 3.8 or later.  Earlier versions of tkinter did not support unicode character escape codes beyond U+FFFF.  The emoji characters have escape codes larger than that.
* The Python tkinter package must be installed on your system.  On Ubuntu that package is called <code>python3-tk</code> and on Fedora it is <code>python3-tkinter</code>.