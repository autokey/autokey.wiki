## Contents 

* [Summary](#summary)
* [Development](#development)
* [Create a beta release](#create-a-beta-release)
* [Create an AutoKey release](#create-an-autokey-release)
* [Debrief the team](#debrief-the-team)
* [Notes](#notes)
* [Version conventions](#version-conventions)

## Summary
1. This structure is used for the repository:
   * **master** is deployed as the current **release**.
   * **develop** is branched off of **master** and is for active development.
   * **beta** is branched off of **develop** and is for any or all commits from **develop** that will be used in a beta **release**.
2. All development is done in your **fork**:
   * An **enhancement** is worked on or created on a temporary branch off of the **develop** branch in your **fork** and if it's accepted by the AutoKey project, is merged into the **develop** branch in the AutoKey repository via a pull request when finished.
   * A **feature** is worked on or created on a temporary branch off of the **develop** branch in your **fork** and if it's accepted by the AutoKey project, is merged into the **develop** branch in the AutoKey repository via a pull request when finished.
   * A **hotfix (critical change)** is worked on or created on temporary branch off of the **master** branch in your **fork** and if it's accepted by the AutoKey project, is merged into the **master** branch in the AutoKey repository via a pull request when finished. Once the hotfix is merged into the **master** branch, that's followed by cherry-picking it onto the **develop** branch to prevent the **develop** branch from falling behind the **master** branch.
   * **Note:** Before investing a substantial amount of time and effort into contributing code or documentation to the project, it would be a good idea to discuss it with the AutoKey team first in an AutoKey [Discussion](https://github.com/autokey/autokey/discussions) or on AutoKey's [Gitter](https://github.com/autokey/autokey/wiki/Gitter) channel to get feedback from other developers and see if your contribution is likely to be accepted.

<img width="382" height="321" alt="release_cycle" src="https://github.com/user-attachments/assets/f3ce724f-50f2-47fb-b953-682b588e98cc" />

## Development
1. Create a **fork** of the [AutoKey](https://github.com/autokey/autokey) repository in your [GitHub](https://github.com) account.
2. Configure the **fork** so that whenever a pull request from a new branch in your **fork** is merged, [GitHub will automatically delete that new branch](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-the-automatic-deletion-of-branches) from your **fork**:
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
   3. When the pull request has been merged into the AutoKey code-base, synchronize the **master** or **develop** branch in your **fork** to pull in the merged code. *Note that if the project has recently performed a release reset, use **Update branch** with the **Discard commits** option on **GitHub** or run `git reset --hard upstream/develop` or `git reset --hard upstream/master` locally to ensure that your fork matches the new, clean history.*
5. If the merged changes were for a **hotfix**:
   1. Cherry-pick the hotfix from the **master** branch to the **develop** branch.
   2. Use a pull request to ask the AutoKey project to merge the cherry-picked hotfix from your **fork** onto the **develop** branch.
   3. Wait for the merge to be accepted.
   4. When the pull request has been merged successfully into the AutoKey code-base, synchronize the **develop** branch in your **fork** to pull in the merged code.*Note that if the project has recently performed a release reset, use **Update branch** with the **Discard commits** option on **GitHub** or run `git reset --hard upstream/develop` locally to ensure that your fork matches the new, clean history.*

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
5. Back up the **master** branch so you can recover if it all goes badly:
   ```bash
   git branch master-backup
   ```
6. Do a hard reset while on the **master** branch to turn the **master** branch into an identical snapshot of the **beta** branch: 
   ```bash
   git reset --hard beta
   ```
7. Update the AutoKey version on the **master** branch:
   1. Use the AutoKey [version conventions](#version-conventions) to update the `CHANGELOG.rst` file on the **master** branch to replace the name of the top section with the name of the next AutoKey release version.
   2. Use the AutoKey [version conventions](#version-conventions) to update the **Version** line in these files on the **master** branch with the next AutoKey release version:
      * `PKG-INFO`
      * `lib/autokey/common.py`
      * `autokey.spec`
8. Tag the **master** branch (this will cause the AutoKey release to be automatically built and published to the [Python Package Index](https://pypi.org/search/?q=autokey) by a [workflow](https://github.com/autokey/autokey/blob/master/.github/workflows/build.yml)). For example:
   ```bash
   git tag v0.97.0
   ```
9. Push the changes from the **master** branch to the AutoKey repository:
    ```bash
    git push --force origin master --tags
    ```
10. Change to the **develop** branch:
    ```bash
    git checkout develop
    ```
11. Do a hard reset while on the **develop** branch to turn the **develop** branch into an identical snapshot of the **master** branch:
    ```bash
    git reset --hard master
    ```
12. Update the AutoKey version on the **develop** branch for the next release cycle:
    1. Use the AutoKey [version conventions](#version-conventions) to update the `CHANGELOG.rst` file on the **develop** branch to add a new section for the next AutoKey beta version.
    2. Use the AutoKey [version conventions](#version-conventions) to update the **Version** line in these files on the **develop** branch with the next AutoKey beta version:
       * `PKG-INFO`
       * `lib/autokey/common.py`
       * `autokey.spec`
13. Push the changes from the **develop** branch to the AutoKey repository:
    ```bash
    git push --force origin develop
    ```
14. Change to the **beta** branch:
    ```bash
    git checkout beta
    ```
15. Do a hard reset while on the **beta** branch to turn the **beta** branch into an identical snapshot of the **develop** branch:
    ```bash
    git reset --hard develop
    ```
16. Push the change from the **beta** branch to the AutoKey repository:
    ```bash
    git push --force origin beta
    ```
17. Announce the **AutoKey release** to our contacts at the various distributions.
18. Announce the **AutoKey release** to the public.
19. Let the **beta** branch go dormant, ignoring it until the next release cycle.
20. Return to [development](#development) to work on the next release cycle.

## Debrief the team
1. Announce the end of the development freeze to the developers.
2. Remind the developers that since the branch history has been wiped to start fresh for the new release cycle, if they have local copies of the repository on their machines, they should not do a `git pull` or it will push the old code back into the remote repository. Instead, they should follow these steps:
  1. Move any uncommitted work or local-only commits on the **develop** branch to a temporary branch. For example:
     ```bash
     git checkout -b my-saved-work
     ```
  2. Update the local references:
     ```bash
     git fetch origin
     ```
  3. Reset the local **develop** branch:
     ```bash
     git checkout develop
     git reset --hard origin/develop
     ```
  4. Reset the local **beta** branch:
     ```bash
     git checkout beta
     git reset --hard origin/beta
     ```

## Notes
* The **Arch** beta package auto-installs from the latest beta branch. The maintainer can update the commit it points to.
* The **Debian** release is not automated. Doing so would require some help.

## Version conventions
* **master**: the current release (example: **0.96.0**)
* **develop**: the next beta that will be released (example: **0.97.0-beta.1**)
* **beta**: the most recent beta (example: **0.96.0-beta.10**)
