During each of the release processes the release owner will be the touch point, has to be aware of possible SDK updates, new bugs etc...

# Start Internal Release

* Edit vName and branch variables in `release.info` in develop branch
* Launch the **StartInternalRegression** in Bitrise

This process will create a branch from the **develop** with the data read from the 'release.info' file

# Start Release Release

* Edit vNAme and branch variables `release.info` in develop branch
* Launch the **StartRegression** in Bitrise

This process will create a branch from the **develop** with the data read from the 'release.info' file

# Start Hotfix Release

* Edit vCode and branch variables `release.info` in develop branch
* Launch the **StartHotfixRegression** in Bitrise

This process will create a branch from the **master** with the data read from the 'release.info' file

