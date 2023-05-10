# Check release branch is updated with:
* In root project buildSystem>dependencies.gradle check:
  * Update SDK: libraries -> dhis2sdk to SDK release version.
  * Check Rule-engine: libraries -> ruleEngine to rule engine release version.
* In `root>app>src>main>res>raw>testing_credentials.json` update login credentials to the three supported versions.

## Check release for Main LEGACY branch:
* TODO: Review DeployToPlaystore and GithubDeployment jobs. now only working for main branch
- wip
***

# Create Jira Filter
* In Jira go to Filter -> Advance Issue Search.
* Filter by _fix version_ and _Android App project_.
* Create the filter by pressing _Save as_ button and adding a name (ie: Patch 2.5.2).
* Once is created, go to details -> Edit permissions:
  * Viewers: Group - Jira software users.
  * Editors: Project - Android App for DHIS2.
* Once is saved, you will see the filter id in the url.
***

# Github notes 
## For patch versions
Run **Bitrise** job **GenerateGitHubNotesOnlyPatch**
To run the job, needs to add jira filter id as a environment variable:
* On Bitrise, start a build.
* Branch: release branch.
* Workflow: GenerateGitHubNotesOnlyPatch.
* Advanced -> Custom Environment Variables: Key = FILTER_ID, value = (The id of the previously created filter). Then click on add the variable.
* Start build.

**NOTE:** Needs to add manually release info panel, please, modify the script _generateReleaseNotes.py_ to add it automatically

## For release versions

For a feature release you will need to do it manually. Contact @marta / @jose for this. Take the release notes from [Android releases repository](https://github.com/dhis2/dhis2-releases/tree/master/android-releases)

In `root>RELEASE.md` modify using the following template:
```
[TITLE]
<table>
<tr> 
<td> 
<img src="https://s3-eu-west-1.amazonaws.com/content.dhis2.org/dhis2-android/android-chrome-384x384.png" width="800"> 
</td> 
<td>
[SUMMARY]
</td>
</tr> 
<tr> 
<td colspan="2" bgcolor="white">
[CONTENT]
</td>
</tr>
</table>
```

### [TITLE]
First line **must** contain release title with the target version: `Android Capture App for DHIS 2 (vX.XX)` with a blank space after it.

### [SUMMARY]
Paste the following content:
```
The new <strong>DHIS2 Android App</strong> allows offline data capture across all DHIS2 data models. Data and metadata are automatically synchronized whenever there is internet access, always keeping the most relevant data for the logged user in the device.
The app is compatible and we support <strong>2.35</strong>, <strong>2.34</strong>, <strong>2.33</strong>.  And has no breaking changes with <strong>2.32</strong>, <strong>2.31</strong>, <strong>2.30</strong> and <strong>2.29</strong>.
```

Update compatible versions with the three last ones:
`In this example as we release 2.4, the compatible versions would be 2.36, 2.35, 2.34.`

Update no breaking changes with the one that is no longer supported:
`In this example 2.33 will move from compatible versions to no breaking changes.`

### [CONTENT] 
In android release document ([example for 2.4](https://github.com/dhis2/dhis2-releases/blob/2.4/android-releases/2.4/ReleaseNote-2.4.0.md)) copy features content in raw mode (exclude Header info and Release info).

### Update Jira filters link
At the bottom of the content body, paste the following paragraphs:

```
You can find in Jira details on the [new features](https://dhis2.atlassian.net/issues/?filter=11918) and [bugs fixed](https://dhis2.atlassian.net/issues/?filter=11919) in this version.

Remember to check the [documentation](https://www.dhis2.org/android-documentation) for detailed information of the features included in the App and how to configure DHIS2 to use it.

Please create a [Jira](https://dhis2.atlassian.net/secure/Dashboard.jspa) Issue if you find a bug or you want to propose a new functionality. \[Project: Android App for DHIS2 | Component: AndroidApp].
```

Update _new features_ link and _bug fixes link_ with the ones that appears at the bottom of the [release document](https://github.com/dhis2/dhis2-releases/blob/2.4/android-releases/2.4/ReleaseNote-2.4.0.md)
***

# Google Play release notes
**Important** Google Play has a 500 character limitation so we have to summarize main features from release documents.
Notes example for "feature releases":

``` 
This new version includes the following features:
- User experience and user interface improvements.
- Indicator form event programs and data sets.
- Local analytics at TEI level.
- Display attributes and data elements on maps.
- Navigate to selected location on maps.
- Working lists.
- Stability improvements.

You can find all details in Jira and Github (github.com/dhis2/dhis2-android-capture-app). 
```

Notes example for "bugfixing releases":
``` 
This is a patch version that fixes:
- ANDROAPP-3983 Cannot use QR to read and populate the search form
- ANDROAPP-3927 Impossible to add TEI when the program has zero search fields
- ANDROAPP-3917 With translated DEs, Horizontal/Vertical Options not keeping values selected
- ANDROAPP-4054 App crashes when searching by Age
....
You can find all the details on Jira and Github.
```

Paste this content in Project `root>whatsnew>whatsnew-en-US`
***

# Committing changes
Commit all these changes in release branch with the message: `build: xx.xx release`

# Merge to main
After committing changes, C.I will run, once it's passed, proceed to **merge release branch** into **main** and **develop**. For this task, launch manually **EndRegression** Job from Bitrise with the release branch as parameter.
**NOTE**: update **EndRegression** job to increment one vCode before merging release branch. this is due to the current version code is in playstore for beta testing.

If jobs fails means that one of the destination branches has conflicts with the release branch, if this occurs, please solve conflicts manually and repeat the process.

In Bitrise, modify the scheduled job **ReadyForTestingAPK** to run in `develop` branch instead of `release/xx`.
In Bitrise, modify the scheduled job **FlowUITest** to run in `develop` branch instead of `release/xx`.

**Note**: Please keep in mind that after the merge to develop is done, you will need to update the SDK module and point to develop branch. Also, you will need to increase in release.info vName to the next milestone.
***

# Publishing

* Run **DeployToPlayStore** job on Bitrise, check In Google Play developer console that uploaded APK is in alpha track.
* Run **GithubDeployment** job on Bitrise, check that there is a draft release for the version.

Once we have **confirmation** to perform the release:
* In Google Play developer console, move APK to production track.
* In Github, publish the draft.
* In Jira, inisde Android App project -> Releases: Select the current release and release it!.

# Monitoring
Once the release is live, is time to check that everything is working as expected:
* Check Sentry releases section to see the crash free rate, it shouldn't decrease.
* Check Sentry issues section for new issues or existing happening again.
* In check Google play reviews and in DHIS2 community if there is any specific issue reported by users.
* Once adoption is over 25%, and everything works as expected, we can set the release as success.