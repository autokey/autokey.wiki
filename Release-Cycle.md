## Contents 

* [Summary](#summary)
* [Development](#development)
* [Create a beta release](#create-a-beta-release)
* [Create an AutoKey release](#create-an-autokey-release)
* [Notes](#notes)
* [Version conventions](#version-conventions)

## Summary
1. This structure is used for the repository:
   * **master** is deployed as the current **release**.
   * **develop** is branched off of **master** and is for active development.
   * **beta** is branched off of **develop** and is for any or all commits from **develop** that will be used in a beta **release**.
2. All development is done in your **fork**:
   * **Enhancements** or **features** are worked on or created on temporary **feature** branches off of the **develop** branch in your **fork** and are merged into the **develop** branch in the AutoKey repository via pull requests when finished.
   * **Hotfixes (critical changes)** are done on temporary **hotfix** branches off of the **master** branch in your **fork** and are merged into the **master** branch in the AutoKey repository via pull requests when finished and are then immediately cherry-picked onto the **develop** branch to prevent the **develop** branch from falling behind the **master** branch.

## Development
1. Create a **fork** of the [AutoKey](https://github.com/autokey/autokey) repository in your [GitHub](https://github.com) account.
2. Configure the **fork** so that whenever a pull request from a new branch in your **fork** is merged, GitHub will automatically delete that new branch from your **fork**:
   1. Open the settings in your **fork**.
   2. Scroll down to the **Pull Requests** section.
   3. Check the **"Automatically delete head branches"** box.
3. Do your work on the code in the **fork**:
   * Regularly keep an eye on the branches in your **fork** and synchronize them if they fall behind the ones in the AutoKey project.
   * Pick one:
     * To create a new **hotfix (critical change)**:
       1. Create a **temporary hotfix branch** off of the **master** branch in your **fork**.
       2. Work on the code in the **temporary hotfix branch**.
       3. Commit your work to your **temporary hotfix branch**.
     * To create a new enhancement or feature:
       1. Create a **temporary feature branch** off of the **develop** branch in your **fork**.
       2. Work on the code in the **temporary feature branch**.
       3. Commit your work to your **temporary feature branch**.
     * To work on an existing feature:
       1. Create a **temporary feature branch** off of the **develop** branch in your **fork**.
       2. Work on the code in the **temporary feature branch**.
       3. Commit your work to your **temporary feature branch**.
4. Offer your work to the project:
   1. Do a pull request:
      * Pick one:
        * Do a pull request to ask the AutoKey project to merge the work from the **temporary hotfix branch** in your **fork** onto the **master** branch in the AutoKey code-base.
        * Do a pull request to ask the AutoKey project to merge the work from the **temporary feature branch** in your **fork** onto the **develop** branch in the AutoKey code-base.
   2. Wait for the pull request to be accepted and merged (this may involve review, testing, feedback, and requests for further changes).
   3. When the pull request has been merged into the AutoKey code-base, synchronize the **master** or **develop** branch in your **fork** to pull in the merged code.
5. If the merged changes were for a **hotfix**:
   1. Cherry-pick the hotfix from the **master** branch to the **develop** branch.
   2. Use a pull request to ask the AutoKey project to merge the cherry-picked hotfix from your **fork** onto the **develop** branch.
   2. Wait for the merge to be accepted.
   3. When the pull request has been merged successfully into the AutoKey code-base, synchronize the **develop** branch in your **fork** to pull in the merged code.

## Create a beta release
1. Announce a development freeze to the developers.
2. Open a terminal window.
3. Clone the [AutoKey](https://github.com/autokey/autokey) repository (this creates the **autokey** sub-directory in the current directory):
   ```bash
   git clone https://github.com/autokey/autokey.git
   ```
4. Change to the cloned **autokey** directory:
   ```bash
   cd autokey
   ```
5. Change to the **develop** branch:
   ```bash
   git checkout develop
   ```
6. Update the AutoKey version on the **develop** branch:
   1. Use the AutoKey [version conventions](#version-conventions) to update the `CHANGELOG.rst` file on the **develop** branch to replace the name of the top section with the new **beta release version** and a new, empty **Develop** section at the top
   2. Use the AutoKey [version conventions](#version-conventions) to update the **Version** line in these files on the **develop** branch with the **beta release version**:
      * `PKG-INFO`
      * `lib/autokey/common.py`
      * `autokey.spec`
7. Push the changes from the **develop** branch to the AutoKey repository:
    ```bash
    git push
    ```
8. Change to the **beta** branch:
   ```bash
   git checkout beta
   ```
9. Update the **beta** branch:
   * Pick one:
     * If the **develop** branch is production-ready, do a hard reset while on the **beta** branch to turn the **beta** branch  into an identical snapshot of the **develop** branch:
       ```bash
       git reset --hard develop
       ```
     * If the **develop** branch still has work in progress:
       1. Do a hard reset while on the **beta** branch to turn the **beta** branch into an identical snapshot of the **master** branch:
          ```bash
          git reset --hard master
          ```
       2. Cherry-pick or merge the commits that should be included in the release from the **develop** branch onto the **beta** branch.
10. If you chose the **second** option in step 9, update the AutoKey version on the **beta** branch:
    1. Use the AutoKey [version conventions](#version-conventions) to update the `CHANGELOG.rst` file on the **beta** branch to replace the name of the top section with the name of the beta release version.
    2. Use the AutoKey [version conventions](#version-conventions) to update the **Version** line in these files on the **beta** branch with the beta release version:
       * `PKG-INFO`
       * `lib/autokey/common.py`
       * `autokey.spec`
11. Tag the **beta** branch (this will cause the beta release to be automatically built by a [workflow](https://github.com/autokey/autokey/blob/master/.github/workflows/build.yml)):
    * Pick one:
      * If this **is** the first beta for the AutoKey release that you're currently working on, create the tag by using the intended AutoKey release version and the beta version in its name. For example:
        ```bash
        git tag v0.97.0-beta.1
        ```
      * If this **is not** the first beta, create the tag from the highest existing beta tag sequentially incremented by 1. For example:
        ```bash
        git tag v0.97.0-beta.2
        ```
12. Push the changes from the **beta** branch to the AutoKey repository:
    ```bash
    git push --force origin beta --tags
    ```
13. Announce the **beta release** to our contacts at the various distributions.
14. Announce the **beta release** to the public for testing and feedback.
15. Once you've received feedback and have finished testing the beta release, create an AutoKey release or return to development:
    * Pick one:
      * If the testing and feedback indicates that changes **are not** necessary, create an AutoKey release.
      * If the testing and feedback indicates that changes **are** necessary, return to [development](#development) and make those changes on the **develop** branch.

## Create an AutoKey release
1. Open a terminal window.
2. Clone the [AutoKey](https://github.com/autokey/autokey) repository (this creates the **autokey** sub-directory in the current directory):
   ```bash
   git clone https://github.com/autokey/autokey.git
   ```
3. Change to the cloned **autokey** directory:
   ```bash
   cd autokey
   ```
4. Change to the **master** branch:
   ```bash
   git checkout master
   ```
5. Back up the **master** branch in your **stash** so you can recover if it all goes badly:
   ```bash
   git stash
   ```
6. Make the **master** branch be an identical copy of the **beta** branch:
   * Pick one:
     * Merge:
       1. Remove any unsaved work on the **master** branch:
          ```bash
          git reset --hard
          ```
       2. Merge the **beta** branch into the **master** branch, favoring the **beta** branch for all conflicts:
          1. Merge the **beta** branch into the **master** branch using the **beta** branch's history (resolving all conflicts in favor of the **beta** branch):
             ```bash
             git merge -s theirs beta
             ```
          3. Enter your commit message and save when prompted.
     * Reset:
       1. Do a hard reset while on the **master** branch to turn the **master** branch into an identical snapshot of the **beta** branch.
          ```bash
          git reset --hard beta
          ```
7. Update the AutoKey version on the **master** branch:
   1. Use the AutoKey [version conventions](#version-conventions) to update the `CHANGELOG.rst` file on the **master** branch to replace the name of the top section with the name of the next AutoKey release version.
   2. Use the AutoKey [version conventions](#version-conventions) to update the **Version** line in these files on the **master** branch with the next AutoKey release version:
      * `PKG-INFO`
      * `lib/autokey/common.py`
      * `autokey.spec`
8. Tag the **master** branch (this will cause the AutoKey release to be automatically built and published to the [Python Package Index](https://pypi.org/search/?q=autokey) by a [workflow](https://github.com/autokey/autokey/blob/master/.github/workflows/build.yml)).
9. Announce the new AutoKey release to our contacts at the various distributions.
10. Push the changes from the **master** branch to the AutoKey repository:
    ```bash
    git push
    ```
11. Announce the **AutoKey release** to our contacts at the various distributions.
12. Announce the **AutoKey release** to the public.
13. Change to the **develop** branch:
    ```bash
    git checkout develop
    ```
14. Do a hard reset while on the **develop** branch to turn the **develop** branch into an identical snapshot of the **master** branch:
    ```
    git reset --hard master
    ```
15. Update the AutoKey version on the **develop** branch for the next release cycle:
    1. Use the AutoKey [version conventions](#version-conventions) to update the `CHANGELOG.rst` file on the **develop** branch to add a new section for the next AutoKey beta version.
    2. Use the AutoKey [version conventions](#version-conventions) to update the **Version** line in these files on the **develop** branch with the next AutoKey beta version:
       * `PKG-INFO`
       * `lib/autokey/common.py`
       * `autokey.spec`
16. Push the changes from the **develop** branch to the AutoKey repository:
    ```bash
    git push
    ```
17. Let the **beta** branch go dormant, ignoring it until the next release cycle.
18. Announce the end of the development freeze to the developers.
19. Return to [development](#development) to work on the next release cycle.

## Notes
* The **Arch** beta package auto-installs from the latest beta branch. The maintainer can update the commit it points to.
* The **Debian** release is not automated. Doing so would require some help.

## Version conventions
* **master**: the current release (example: **0.96.0**)
* **develop**: the NEXT beta that WILL be released (example: **0.96.1-beta.0**)
* **beta**: the most recent beta (example: **0.96.0-beta**)
