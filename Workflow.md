# Milestones
* Our work cadence is split in **4 weeks** cycles called milestones. 
* The last week is to fix possible defects generated during the regression and stability issues.
* The team will do a **milestone planning** meeting to add the estimated work scope based on a **prioritized backlog**.
* During the milestone, the team will be **pulling** tickets from the **TODO** column which is sorted by internal rank (priority).
* All the **tasks** completed during the milestone will be merged into **develop**.
* When a milestone finishes: 
  * **Release candidate branch** will be created from **develop** freezing the code covered during this milestone.
  * After created the release branch, the **version code** is increased in develop to the next internal version.
* Release candidate branch starts a **testing regression** to validate the integration of all the tasks. 
  * Any **defect** created by the tasks will be fixed over the release candidate branch.
  * Any **other** issue found in the regression will be moved to the backlog in order to be prioritized.
* Once the regression is finished, release branch will be merged into master and master into develop.

# Releases
Version codes: We have four numbers: **Mayor**, **Minor**, **Patch** and **Internal**: i.e. 2.4.0.2. The last number is only internal, not visible for published versions.

To be documented: Mayor, minor.

## Patch versions
* When a patch version is planned, the **last internal** release will become in the **next patch** version:
* Update master version code from internal to patch: i.e. 2.4.0.2 will move to 2.4.1.
* Update develop version code to the first internal of the new patch: i.e. 2.4.0.3 will become in 2.4.1.1
* Start publishing process.

## Internal releases
* Every release candidate generated after a milestone will be considered at first as an internal release.
* This release will follow all the release workflow, except the publishing process.

## Hot fix
* If there is the need to do a hot fix because of a critical issue, a hot fix branch will be created from master in order to fix this explicit issue.
* Once the issue is finished, the hot fix release will merge with master and master into develop.
* Start publishing process.