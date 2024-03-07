The software development lifecycle (SDLC) is the cost-effective and time-efficient process that development teams
use to design and build high-quality software.

## Implement and Maintain

1. Create an issue and assign it to a contributor.\
_[Creating an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-an-issue#creating-an-issue-from-a-repository)_
2. Create a `local` branch to make the changes in and give it a meaningful name for the task.\
_When working in a local branch just use commit to allow squashing before pushing the changes to_ `origin`
3. In the development section of the issue assign the branch once it is pushed to `origin`\
_[Manually linking a pull request or branch to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue#manually-linking-a-pull-request-to-an-issue-using-the-pull-request-sidebar)_

<details><summary>Pull request</summary>

4. Create a pull request listing the modifications and the issues they relate to.\
   _[Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword)_
5. Review and merge the pull request. A workflow is automatically triggered on merge to perform a release build.\
   _[Merging a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/merging-a-pull-request#merging-a-pull-request)_
6. Once the triggered workflow has completed successfully the branch associated with the pull request can be deleted.\
   _Locally_, switch back to the `main` branch and:\
   a. Pull the merged changes for `main`\
   b. Delete the `local` branch.
7. Close as `completed` any related issues if not associated with the pull request.

</details>

<details><summary>Publish release</summary>

8. Update the documentation and publish to GitHub pages.
9. Update the Change Log README files for any changed packages, then commit and push the changes.\
   a. Follow the steps in `Pull request`\
   a. Create a tag on the `main` branch for the last commit and push all tags to `origin`\
   b. Create a draft release using the new tag and generate the release notes.
10. Publish the release. A workflow is automatically triggered on publish to upload any new package versions to NuGet.

### Working with tags

<details><summary>Create a new tag</summary>

~~~powershell
git branch # Check the current branch is main
git tag -a [tag-name] -m "New package versions" # Create a tag
git push --follow-tags # Push tag to origin
~~~

</details>
<details><summary>Delete a tag</summary>

~~~powershell
git tag -d [tag-name]
~~~

</details>

</details>