# Contents 

* [About](#about)
* [Clone a pull request](#clone-a-pull-request)
* [Clone the repository](#clone-the-repository)
* [Delete a clone](#delete-a-clone)
* [Edit a clone](#edit-a-clone)
* [Prepare your computer or virtual machine for development](#prepare-your-computer-or-virtual-machine-for-development)
* [Run a clone](#run-a-clone)
* [Run tests on a clone](#run-tests-on-a-clone)
* [Try out a build](#try-out-a-build)
* [Update a clone](#update-a-clone)

### About

This page provides the steps for doing some of the tasks you may want to do on the command-line when contributing to the [AutoKey project](https://github.com/autokey/autokey). The sections are alphabetized and don't necessarily present the entries in the order in which you'd use them.

### Clone a pull request

1. Open the repository's home page in your browser.
2. Click **Pull requests** in the toolbar.
3. Get the number of the pull request from its description in the list.
4. Open a terminal window in the directory in which you'd like to create the clone's subdirectory.
5. Clone the AutoKey repository:
   ```
   git clone https://github.com/autokey/autokey.git
   ```
6. Press the **Enter** key to create the **autokey** subdirectory inside of the current directory.
7. Change to the directory you just created:
   ```
   cd autokey
   ```
8. Fetch the pull request by its number and put it into the specified new branch (replace **844** with your pull-request number):
   ```
   git fetch origin pull/844/head:pull_844
   ```
9. Change to the new branch you just created (replace **844** with your pull-request number):
   ```
   git checkout pull_844
   ```

### Clone the repository

1. Open the repository's main GitHub page in your browser (note that this can be one of your repositories or a remote repository not owned by you).
2. Click the **Code** button.
3. Click the clipboard icon to the right of the URL.
4. Open a terminal window in the directory in which you'd like to create the clone's subdirectory.
5. Create the clone in the **autokey** subdirectory inside the current directory: `git clone https://github.com/autokey/autokey.git`

### Delete a clone

After cloning a repository, if you've messed up the changes you've made to the files or if you're done working on the code, you can just delete the clone's directory inside of your virtual machine. This will have no effect on the remote repository you cloned it from.

### Edit a clone

Make any changes you feel are needed in the local files in your clone. Note that this has no effect on the remote repository unless you push the changes back to the remote repository.

### Prepare your computer or virtual machine for development

1. Grab all available operating-system updates.
2. Update the **apt** database: `sudo apt update`
3. Install **pip3**: `sudo apt install python3-pip`
4. Install **tkinter**:  `sudo apt install python3-tk`
5. Install **Xvfb**: `sudo apt install python3-pytest-xvfb`
6. Install **tox**: `sudo apt install tox`
7. Create a [GitHub personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token).
8. Configure your **git** username by replacing **John** with your username: `git config --global user.name "John"`
9. Configure your **git** user email by replacing John Doe's email address with yours: `git config --global user.email "john.doe@example.com"`
10. (Optional) Configure your **git** editor as **nano** instead of the default of **vim**: `git config --global core.editor "nano"`
11. (Optional) Configure your **git** pushes to tracking so that they'll go wherever they're being tracked to go automatically based on your clone command: `git config push.default tracking`

### Run a clone

Once a clone is on your system, you can run the cloned copy of AutoKey without installing it. See the [Trying out a clone of AutoKey](https://github.com/autokey/autokey/wiki/Running-Tests#trying-out-a-clone-of-autokey) steps on the [Running Tests](https://github.com/autokey/autokey/wiki/Running-Tests) wiki page.

### Run tests on a clone

GitHub Actions can be run locally on your machine or inside of your virtual machine.

* **Run the tests:**
  1. Open the clone's directory in a terminal window.
  2. Choose a testing command to run:
     * Run a lint test: `tox -e lint`
     * Run all tests for all platforms in all environments: `tox`
     * Run all tests for all platforms in the environment that tox is installed in: `tox -e test`
     * Run all tests for all platforms in all environments, recreating the virtual environments first: `tox -r`
     * Run all tests for all platforms in all environments, recreating the virtual environments first: `tox --recreate`
     * Run all tests for the specified platform in the specified environment: `tox -e py37-test`
     * Run all tests for the specified platforms in the specified environments: `tox -e 'py3{7,11}'-test`
     * Run all tests for all platforms iusing the version of Python in PATH: `tox -e py`
     * Run all tests for the specified platform in all environments: `tox -e py37`
     * Run individual tests on specified files that start with **test_**:
       * Run an individual test on the specified file: `tox -- tests/create_single_phrase.py`
       * Run an individual test on the specified file: `tox -- tests/engine_helpers.py`
       * Run an individual test on the specified file: `tox -- tests/test_common.py`
       * Run an individual test on the specified file: `tox -- tests/test_configmanager.py`
       * Run an individual test on the specified file: `tox -- tests/test_iomediator.py`
       * Run an individual test on the specified file: `tox -- tests/test_macro.py`
       * Run an individual test on the specified file: `tox -- tests/test_phrase.py`
       * Run an individual test on the specified file: `tox -- tests/test_phrase_runner.py`
     * Run the clean, coverage, and report tests: `tox -e clean,coverage,report`
* **Interpret the test results:**
  * When interpreting the test results, note that tests can be marked by the developers with **skip** or **xfail** if they're expected to fail for some reason, as they might be with a feature not implemented yet or an unfixed bug.
    * Marking a test with **skip** will prevent that test from being run at all.
    * Marking a test with **xfail** will run that test so you can check if it still fails or not.
* **Interpret the tox output:**
  * **SKIPPED** means that a test marked with **skip** wasn't tested, as expected.
  * **XFAIL** means that a test marked with **xfail** failed the test, as expected.
  * **XPASS** means that a test marked with **xfail** passed the test.
* **Additional notes:**
  * The **.tox** directory grows each time the **tox** command is run. It can be [manually removed, removed internally if its output contains no errors, or destroyed and recreated each time](https://stackoverflow.com/questions/59563746/how-to-clean-a-tox-environment-after-running).
  * Exit codes for the `tox` command: [https://docs.pytest.org/en/stable/reference/reference.html#exitcode](https://docs.pytest.org/en/stable/reference/reference.html#exitcode)

### Try out a build

If you've got what seems like a good working copy of the code, it's time to build it into files that can be installed on a machine so you can try it out and see if it works.

**TODO:** Find out if there's any difference between doing the build from the zip file, the way it's done below, and doing it from a a cloned copy of the fork.

1. Open a virtual machine.
2. Open a browser inside the virtual machine.
3. Go to the repository's main page on GitHub.
4. Choose the branch that you'd like to build.
5. Click the **Code** button.
6. Click **Download ZIP** from the drop-down menu.
7. Extract the zip file, creating a directory that contains the contents of the repository.
8. Open that directory in a terminal window.
9. Pick one:

   * Install AutoKey:
     ```
     pip3 install .
     ```
   * Build AutoKey:

     1. Build the packages in the parent directory: `dpkg-buildpackage -us -uc`
     2. Test the build:
        1. Change to the parent directory: `cd ..`
        2. Install the GTK version: `sudo dpkg --install autokey-gtk_<version>.deb autokey-common_<version>.deb`
        3. Install the Qt version: `sudo dpkg --install autokey-qt_<version>.deb autokey-common_<version>.deb`
        4. Install any missing dependencies: `sudo apt install -f`
        5. See if the build works, where it puts AutoKey, and any messages/errors it generates.
        6. If everything works, copy the `.deb` files it produced to a clean virtual machine and see if they'll install and work properly there.
        
        ***TODO:** An alternative may be to run `autokey/debian/build.sh` to build the **.deb** files, but that might be run automatically when following the steps above.*

### Update a clone

If there are changes to the remote repository, you'll want to update your clone. To do that:

* Pick one:

  * Update the current branch with changes from the remote repository:

      ```
      git pull
      ```
  * Check what's new on the remote repository before updating the current branch:

    1. Check what has changed in the remote repository on the current branch:

       ```
       git fetch
       ```
    2. Update the current branch with the change(s):

       ```
       git merge
       ```
