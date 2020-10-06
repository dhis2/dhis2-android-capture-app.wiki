Git allows the usage of branches, which means having the code organized in different lines of work. This allows any developer to divert from a specific line of work to perform a fix, or to create a new release, etc. As a general rule we work on fixes that are committed to the _master_ branch and we freeze a branch per release. We also tag the code for each published release. With this in mind, it should be very easy for any developer to compile the application for any release.

_Note: read more on branches and tags on the git official documentation_
* https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell
* https://git-scm.com/book/en/v2/Git-Basics-Tagging

The information published by the DHIS2 Android team whenever there is a new release includes the information needed to compile the application. For example, from this announcement in the DHIS2 community or in the Github release information:

<table>
<tr>
<td>[[images/community_annoucement.png]]<br />Community annoucement</td>
<td>[[images/release_annoucement.png]]<br />Github release</td>
</tr>
</table>

In both cases we can see that the released App is using:
* **App**: 2.1.2
* **SDK**: 1.1.2
* **Rule Engine**: so far we have not included this information as it hasn’t been changing but will be included in future releases. Getting the branch is possible though by inspecting the Github release information, in this case, we can get that the branch was android_2.0.1.

Note: we use semantic versioning to tag the releases of the submodules. Read more about this on the official [website](https://semver.org/)

We need to focus on the App version we want to compile disregarding the SDK and the Rule Engine. In this example we are going to use the 2.1.2 and so, we can click on the release information tag (image on the left) or manually find the tag in the main repository code (image on the right). Both will take us to the same “point in time” where we can get the rest of the information we need.

<table>
<tr>
<td>[[images/release_info_tag.png]]</td>
<td>[[images/sourcecode_info_tag.png]]</td>
</tr>
</table>

By clicking there we will be able to see the tags for the SDK and the RuleEngine if we check the repository:

[[images/sdk_re_tags.png|SDK and Rule Engine tags]]

In this case we can obtain that the version 2.1.2 was compiled with:
* SDK tag: 18d180e
* RuleEngine tag: 10af7eb

In Android Studio we can choose the branches or tags we are going to be working within the bottom right corner (clicking on Git). In this example we are choosing the ones mentioned above:

[[images/vscode_git.png|Visual Studio Code checkout]]
