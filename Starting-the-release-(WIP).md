During each of the release processes the release owner will be the touch point, has to be aware of possible SDK updates, new bugs etc...

# Start Internal Release

* In **develop** branch, edit `release.info` file with:
  * **vName** the internal version.
  * **vBranch** the new release branch: 'release/version'.
* Commit and push these changes.
* Launch the **StartInternalRegression** in Bitrise.
* In Bitrise workflow -> triggers, update the trigger for **releases** to `release/version`.

This process will create a branch from the **develop** with the data read from the 'release.info' file

* In develop branch update dependencies.gradle vName to next internal number (ie: if release is 2.5.1, develop will be 2.5.1.1)

# Start Production Release

* In **develop** branch, edit `release.info` file with:
  * **vName** the production version.
  * **vBranch** the new release branch: 'release/version'.
  * **sdkVersion** the branch of the SDK for this release.
* Update **develop** branch with SDK release branch.
* Commit and push these changes.
* Launch the **StartRegression** job in Bitrise.
* In Bitrise workflow -> triggers, update the trigger for **releases** to `release/version`.

This process will create a branch from the **develop** with the data read from the 'release.info' file

* In develop branch, update `dependecies.gradle` **vName** to next internal number (ie: if release is 2.5, develop will be 2.5.0.1)

# Start Hotfix Release
(this description is in a WIP status)
* Edit vCode and branch variables `release.info` in develop branch
* Launch the **StartHotfixRegression** in Bitrise.
* In Bitrise workflow -> triggers, update the trigger for **hotfix** to `hotfix/version`.

This process will create a branch from the **master** with the data read from the 'release.info' file

