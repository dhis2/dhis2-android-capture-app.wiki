# Branching
## Daily work
## Releases
Our daily work will be grouped in 3 weeks sprint cycles called milestone. 
Previously a milestone, the team will do a milestone planning meeting to add to the milestone backlog the estimated work scope based on a prioritized backlog.
All the work during the milestone will be merged in develop.
When the milestone finishes, a release candidate branch will be created from develop freezing the code covered during this milestone.
This branch starts a testing regression progress to validate the integration of all the tasks, any defect created by the tasks will be fixed over the release candidate, any other issue non related to the tasks found in the regression will be moved to the backlog to be prioritized.

## Hotfix
critical from master