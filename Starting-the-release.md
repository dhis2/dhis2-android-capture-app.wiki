During each of the release processes the release owner will be the touch point, has to be aware of possible SDK updates, new bugs etc...

# Starting the Release
This process will create the release branch from a **baseBranch** generating a new one with the format: `release/vName`.

* Launch **Release start** job in **Github Actions** with the parameters:
  * Use workflow from **develop**. 
  * **Release version name**: the new release version (ie: 2.9.1).
  * **Development version name**: the next development version which will remain on the base branch (ie: 2.10-DEV).
* In Bitrise, modify the scheduled job **ReadyForTestingAPK** to run in `release/xx` branch instead of `develop`.
* In Slack, in the **android-app-dev** channel, write a message informing that the release has started. 
