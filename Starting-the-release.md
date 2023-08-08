During each of the release processes the release owner will be the touch point, has to be aware of possible SDK updates, new bugs etc...

# Starting the Release
This process will create a branch from the **develop**

* In **develop** branch, make sure that `gradle/libs.versions.toml` file:
  * **vName** is the production version.
* Commit and push any require change with the message: **[RELEASE/XX.X] Starting Release**.
* Launch the **StartRegression** job in Bitrise.
* In Bitrise, launch **DeployToPlayStore** job with release branch as parameter.
* In Bitrise, modify the scheduled job **ReadyForTestingAPK** to run in `release/xx` branch instead of `develop`.
* In Bitrise, modify the scheduled job **FlowUITest** to run in `release/xx` branch instead of `develop`.
* In **develop** branch, edit 'dependencies.gradle' version name to next version plus -Dev suffix (ie: 2.8.1-DEV). Commit and push changes.

# Start Hotfix Release
When need to create a hotfix (not patch version) from the last release (master), follow these steps:
* Launch the **StartHotfixRelease** in Bitrise adding a custom environment variable in "advanced -> Custom Environment Variables" with:
  * **key:** RELEASE_NAME
  * **value:** the hotfix version (ie: 2.8.1.1).

This process will create a branch from **master**.

