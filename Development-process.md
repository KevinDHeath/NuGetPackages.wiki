## Working with code

1. Create an issue and assign it to a developer.
2. Create a local branch _(based on main)_ to handle the issue _(give it a meaningful name for the issue)._
3. When working in the local branch use commit only. _(Push will upload the branch to `origin`)_\
The commits can be squashed locally if necessary.

<details><summary>Branch merge</summary>

1. Create a pull request mentioning all the changes and the issues they relate to.\
   [Link a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword)
2. Review and merge the pull request into the main branch. _Use Squash if necessary_.
3. Close as completed any related issues if not associated with the pull request.
4. Once the triggered workflow has completed, delete the working branch in GitHub.
5. Locally, switch back to the main branch and pull the changes down.
6. Delete the local working branch.

</details>
&nbsp;
<details><summary>New release</summary>

1. Update the Change Log README files for any changed packages, then commit and push the changes.\
   a. Follow the steps in Branch merge.\
   a. Create a tag on the main branch for the last commit and push all tags to `origin`\
   b. Create a draft release using the tag and generate the release notes.

2. Publish the release before making any other changes\
   See [Nuget Publication Checklist](https://ardalis.com/nuget-publication-checklist/)
3. When the release is published the `Upload to NuGet` workflow is automatically triggered.
~~~powershell
git branch # Check the current branch is main
git tag -a v2024.2.2 -m "New package versions" # Create a tag
git push --follow-tags # Push tag to origin
~~~

</details>
