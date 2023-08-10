During each of the release processes the release owner will be the touch point, has to be aware of possible SDK updates, new bugs etc...

# Starting the Release
This process will create the release branch from a **baseBranch** generating a new one with the format: `release/vName`.

* In **baseBranch**, make sure that `gradle/libs.versions.toml` file:
  * **vName** is the new release version.
  * Commit and push any require change with the message: **[RELEASE/XX.X] Starting Release**.
* Launch **Release start** job in **Github Actions** with the parameters:
  * Use workflow from: the **baseBranch**. 
  * Release version name: the **vName**.
* In Bitrise, modify the scheduled job **ReadyForTestingAPK** to run in `release/xx` branch instead of `develop`.
* In **baseBranch** branch, edit `libs.versions.toml` vName to the next version plus -Dev suffix (ie: 2.9-DEV). Commit and push changes.

