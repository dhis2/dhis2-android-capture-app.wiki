During each of the release processes the release owner will be the touch point, has to be aware of possible SDK updates, new bugs etc...

# Start Internal Release

* Edit vName and branch variables in `release.info` in develop branch
* Commit and push these changes.
* Launch the **StartInternalRegression** in Bitrise

This process will create a branch from the **develop** with the data read from the 'release.info' file

* Update develop branch:
 * In dependecies.gradle edit vName to next internal number (ie: if release is 2.5.1, develop will be 2.5.1.1)

# Start Production Release

* Edit vNAme and branch variables `release.info` in develop branch.
* Update develop branch with SDK release branch.
* Commit and push these changes.
* Launch the **StartRegression** job in Bitrise.

This process will create a branch from the **develop** with the data read from the 'release.info' file

* Update develop branch:
 * In dependecies.gradle edit vName to next internal number (ie: if release is 2.5, develop will be 2.5.0.1)

# Start Hotfix Release

* Edit vCode and branch variables `release.info` in develop branch
* Launch the **StartHotfixRegression** in Bitrise

This process will create a branch from the **master** with the data read from the 'release.info' file

