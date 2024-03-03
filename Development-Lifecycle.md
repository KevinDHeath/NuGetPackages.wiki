The software development lifecycle (SDLC) is the cost-effective and time-efficient process that development teams
use to design and build high-quality software.

## Implement and Maintain

1. Create an issue and assign it to a contributor.
2. Create a _local working_ branch to make the changes _(give it a meaningful name for the task)._
3. When working in a _local_ branch use commit only. _(Push will upload the branch to GitHub)_\
This allows for commits to be squashed locally, if necessary, before pushing them to GitHub.

<details><summary>Pull request</summary>

4. Create a pull request listing the modifications and the issues they relate to.\
   _[Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword)_
5. Review and merge the pull request. When the pull request is merged a workflow is automatically triggered to perform a release build.\
   _[Merging a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/merging-a-pull-request#merging-a-pull-request)_
6. Close as `completed` any related issues if not associated with the pull request.
7. Once the triggered workflow has completed the branch associated with the pull request can be deleted.\
   _Locally_, switch back to the `main` branch and:\
   a. Pull the merged changes for that branch.\
   b. Delete the _local working_ branch.

</details>

<details><summary>Publish release</summary>

8. Update the Change Log README files for any changed packages, then commit and push the changes.\
   a. Follow the steps in `Pull request`\
   a. Create a tag on the `main` branch for the last commit and push all tags to `origin`\
   b. Create a draft release using the new tag and generate the release notes.
9. Publish the release. When the release is published a workflow is automatically triggered to upload any new
   package versions to NuGet.

</details>

## Working with tags

1. Create a new tag:
~~~powershell
git branch # Check the current branch is main
git tag -a [tag-name] -m "New package versions" # Create a tag
git push --follow-tags # Push tag to origin
~~~

2. Delete a tag:
~~~shell
git tag -d [tag-name]
~~~