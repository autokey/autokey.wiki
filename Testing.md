***
## Table of Contents
* [Suggested AutoKey features to try out](#suggested-autokey-features-to-try-out)
* [Trying out a clone of the current release](#trying-out-a-clone-of-the-current-release)
* [Trying out a clone of a pull request](#trying-out-a-clone-of-a-pull-request)
* [Unit tests](#unit-tests)
***

## Suggested AutoKey features to try out
The following list contains some basic features to try out in AutoKey when there's a call for testing or when there's a new beta or full release:
1. Run `autokey-gtk` in verbose mode.
2. Do these tests in any order, adding in some of your own customized tests if you like:
   * Check the terminal window for traceback errors.
   * Use all of AutoKey's menu entries.
   * Go into all of AutoKey's settings to make sure they're accessible and work and that the version is correctly listed.
   * Run all of AutoKey's default phrases and scripts  from the "play" button in the AutoKey interface.
   * Run all of AutoKey's default phrases and scripts  from a hotkey.
   * Run all of AutoKey's default phrases and scripts  from an abbreviation.
   * Change each of the settings on a phrase and try each of them out.
   * Create and try out a new phrase.
   * Create and try out a new script.
3. Repeat steps 1 and 2 with `autokey-qt`.

## Trying out a clone of the current release
You can try out the code by cloning it and testing it locally on your machine without having to install it. This is a great way to help the developers when they've created new features or fixed issues and would like feedback from users. It's also a great way to test out your own code if you'd like to do some AutoKey developing of your own.

1. Prepare your system before cloning:
   1. **Important** - Make sure that AutoKey is or was [installed](https://github.com/autokey/autokey/wiki/Installing) on your computer (from your distribution's package manager, etc.) so that you'll already have all of its dependencies.
   2. **Optional** - Configure **git** on your system:
      * Configure your git username by replacing **John** with your username: `git config --global user.name "John"`
      * Configure your git user email by replacing John Doe's email address with yours: `git config --global user.email "john.doe@example.com"`
      * Configure your editor as **nano** instead of the default of **vim**: `git config --global core.editor "nano"`
      * Configure your pushes to tracking so that they'll go wherever they're being automatically tracked to go: `git config push.default tracking`
2. Back up your AutoKey configuration directory:
   1. Open a terminal window on your computer.
   2. Back up your AutoKey configuration directory: `cp -r ~/.config/autokey ~/.config/autokey-backup`
3. Clone the repository:
   1. Change to the directory in which you'd like to create the clone's sub-directory.
   2. Clone the repository: `git clone https://github.com/autokey/autokey.git`
4. Run the clone:
   * Run the clone manually:
     1. Change to the **autokey** directory that you just created: `cd autokey`
     2. Create a virtual environment directory inside of the **autokey** directory: `python3 -m venv venv`
     3. Activate the virtual environment: `source venv/bin/activate`
     4. Change to the **/lib** directory: `cd lib`
     5. Run the AutoKey module in either **GTK** or **Qt** mode:
        * AutoKey GTK: `python3 -m autokey.gtkui`
        * AutoKey Qt: `python3 -m autokey.qtui`
   * Run the clone from anywhere by replacing the example `~/Desktop/autokey` path with the path to your clone:
     * AutoKey GTK: `cd ~/Desktop/autokey; source venv/bin/activate; cd lib; python3 -m autokey.gtkui`
     * AutoKey Qt: `cd ~/Desktop/autokey; source venv/bin/activate, cd lib; python3 -m autokey.qtui`
	 * Note that command-line options (like `-c` can be added to the end of any of those AutoKey commands.
5. When you're finished testing either of those clones, close AutoKey normally.
6. If you're finished with all of your testing and would like to get rid of the clone, delete the clone's directory. Otherwise, you can keep it and use these steps again for further testing another time.

## Trying out a clone of a pull-request
You can try out a pull-request by fetching the pull-request into a cloned copy of AutoKey:

1. Create a virtual machine with an **Ubuntu live CD** in it.
2. Boot into the Ubuntu live CD.
3. Open a terminal window.
4. Issue each of these commands, one after another, replacing each instance of **1004** below with the number of the pull-request that you'd like to test, and pressing the **Enter** or **y** key any time you're prompted with a **Y/n** question to accept all of the installations:
   ```bash
   sudo apt-get update
   sudo apt-get install git
   sudo apt-get install python3-pip
   sudo apt-get install python3-venv
   sudo apt-get install libcairo2-dev
   cd Desktop
   git clone https://github.com/autokey/autokey.git
   cd autokey
   git fetch origin pull/1004/head:pull_1004
   git checkout pull_1004
   python3 -m venv venv
   source venv/bin/activate
   xargs -a apt-requirements.txt sudo apt install -y
   pip install -r pip-requirements.txt
   pip install packaging
   pip install packaging pyasyncore evdev
   cd lib
   # Run **autokey-gtk**:
   python3 -m autokey.gtkui -cl
   # Or Run **autokey-qt**:
   python3 -m autokey.qtui -cl
   ```
   Note that if you want to test out building AutoKey, you'd want to add the `sudo apt-get install build-essential` command in along with the other installations.

## Unit tests
The unit test suite has two requirements:
*  Pytest:
   * [Pytest on GitHub](https://github.com/pytest-dev/pytest)
   * [Pytest on PyPI](https://pypi.org/project/pytest/)
*  PyHamcrest:
   * [PyHamcrest on GitHub](https://github.com/hamcrest/PyHamcrest/)
   * [PyHamcrest on PyPI](https://pypi.org/project/PyHamcrest/)

Running the test suite is integrated into `setup.py`. The tests can be run on the command-line by running `python3 setup.py test` or `setup.py test` from the repository's root directory.
