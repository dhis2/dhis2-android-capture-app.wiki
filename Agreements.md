# Android App: Testing, CI, Jira and Processes

## Gitflow
After Release beta 2.0.0 and next sprint we will be working with the full gitflow, this means:
* The develop branch should be used as the main one for working with jira issues instead of branches like “2.0.0_beta”. 
* Pushes to develop/master/release_branch should not happen, instead we should open a Pull request.
* When the development of the sprint is finished (after 3 weeks) a branch will be created (ej: 2.0.1_beta) this branch will be freezed and Nancy will perform regression on it. In this branch “2.0.1_beta” only issues fixed reported by nancy will be merged. 
* If someone is developing something during regression it should be merged in develop, this means that will be included in the next sprint, not the current one. 
* When the regressions are finished and nancy gives the okay, we have to merge the release branch (“2.0.1_beta”) to master and tag it, then merge to develop as well.
* If a version has been released to play store and some important bugs have been found in PROD we might need to create a hotfix. In this case, we open a branch from master called ex: “2.0.2_hotfix_beta”. We fix the issues and merge them in this branch (keep in mind that CI should give green for every issue) then the hotfix branch will be merge in develop too.
* PR with translations are opened automatically pointing to develop. This is fine until we create a release/sprint branch that is frozen for regression. If during regression a PR is opened with a translation pointing to develop we’ll ignore it and wait for the PR to master. Doing this we make sure to not include other things that have been merged to develop.


## Jira
* The splitting phase for user stories should happen in the backlog @Marta @Pablo @Jaime @Jose, ideally all related user story should be under an “epic” and in this phase of splitting we can start thinking things about testing in a higher level (do we need access to a bigger db in specific server to test this?, stress tests?) and work on enabling these things.
If during analysis someone detects that a user story might be too big and can be splitted so that multiple devs can work in parallel, let the team know this.
* Tickets should never have empty description or zero info about how to test them, think that another developer will test it, having notes, description, what have been “add/modify” in the code, adding info about corner cases etc.. will help a lot to identify bugs in earlier stages. This should be done in the analysis column.
  * Analysis phase : Scheduled meeting with Quadram.
* When someone is testing a ticket if a bug is found, we should add a flag to the jira ticket and comments explaining to the developer what has been * found. With the jira flag, it’s very easy to identify visually which tickets contain bugs.
* Everytime a developer finishes a ticket that was in progress, instead of starting to develop another ticket. We should always look at the right side of the board, this means that the developer should help in the “In review” column. The tickets that are in “In review” are close to finishing the development cycle and therefore more likely to be included in the sprint/release, on top of this we’ll be avoiding bottleneck in the “In review” column.
* After the “code review” of a ticket has finished, the next state is “testing”. Here the developer will test the ticket and later assign it to nancy. 
* The user in charge of the testing phase must merge the PR if everything is fine and there is no conflicts. Otherwise, the dev that opened the PR should be noticed.

## Jira Template for analysis
WIP -> Link to templates

## Pull request 
* Add a github label to PR (unit test, bug etc…)
* Before opening a PR we’ve agreed to run klint autoformatting.
* Every developer that opens a PR has the ownership for merging it and also checking that git submodules are not being broken. In addition to this, he should take care of the comments written in his PR and not forget about it, so that the PR is not dead waiting.
* He should merge ONLY when all reviewers approved the PR, the PR has tests and CI gives green check (not your laptop/pc). A PR should never be merged with red CI.
* If a reviewer suggests comments, the PR should also be reviewed after the owner made the changes.
* If CI is broken when merging the PR, the dev who merge has to fix it (if he is the one who breaks it). It’s not an option to work with a red CI.
* For code reviews and responding comments please follow the guidelines
  * https://docs.google.com/presentation/d/10YDb-BEHcQQRbKV3mIAqIsH1MXKjxC8Rez31lqiZCEk/edit?usp=sharing

## Code reviews
* Reviewer script will set external variables with the slack usernames of the reviewers. Then, the slack message will tag them.
* APK train leaves on friday at 15:00, if an issue has not been merged by that time it will have to wait till next week.
* By default the work context won’t be broken unless self-decided or by team consensus 
* On the days before the release the team can decide to be more or less strict with the above points

## CI and Bitrise
* Right now: Builds are trigger everyTime a developer open a PR and pushes (PR, Beta/Develop, Master) 
* Here you can find a list of tasks that want to be automated with CI (feel free to add more)
https://docs.google.com/document/d/1NOFXq6H963Himop1rXluyqOOyCwIH0rbZux5yT3cyhg/edit?usp=sharing 


## Kotlin
* Careful about full automatic translation between java/kotlin from the IDE. Most of the time the kotlin code just looks like java and not “kotlin”, also it does not take advantage of “?” features or many others with more potential (lambdas, lists, etc..). 

## Sprints
* We’ve agreed to a 1 month sprint (3 development weeks with 1 regression + issues). This could change over time until we find the best sprint/timing for us.
* Every Friday (perhaps Wednesday) Nancy will get a debug APK on her mail. (This could change too).


## SDK and APP alignment
* After the development of the sprint finishes, the sdk submodule of the app will point to a frozen branch that was generated by the sdk team
* During development we should never point to a commit sdk module unstable, if the last one is not stable we should point to the previous one.

## Unit Test
* All new development should have its own unit tests.
* If the unit test class does not exist, the developer will carry out any refactor needed to create and initialize any test for the desired class.
* Code reviewers should watch over any missing unit tests before approving a pull request.
