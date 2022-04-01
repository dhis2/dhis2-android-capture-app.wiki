During each of the release processes the release owner will be the touch point, has to be aware of possible SDK updates, new bugs etc...

# Starting the Release
This process will create a branch from the **develop** with the data read from the 'release.info' file

* In **develop** branch, edit `release.info` file with:
  * **vName** the production version.
  * **vBranch** the new release branch: 'release/version'.
  * **sdkVersion** the branch of the SDK for this release.
* Update **develop** branch with SDK release branch.
* Commit and push these changes.
* Launch the **StartRegression** job in Bitrise.
* In Bitrise workflow -> triggers, update the trigger for **releases** to `release/version`.


# Start Hotfix Release
(WIP)
When need to create a hotfix (not patch version) from the last release.
* Edit vCode and branch variables `release.info` in develop branch
* Launch the **StartHotfixRegression** in Bitrise.
* In Bitrise workflow -> triggers, update the trigger for **hotfix** to `hotfix/version`.

This process will create a branch from the **master** with the data read from the 'release.info' file

