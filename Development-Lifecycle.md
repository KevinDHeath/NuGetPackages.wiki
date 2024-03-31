The software development lifecycle (SDLC) is the cost-effective and time-efficient process that development teams
use to design and build high-quality software.

## Implement and Maintain

1. When an issue is created assign it to a contributor.\
   *[Creating an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-an-issue#creating-an-issue-from-a-repository)*
2. The contributor should create a `local` branch to make the changes in and give it a meaningful name.\
   *When working in the branch just use commit to allow squashing before pushing the branch to* `origin`
3. In the development section of the related issues assign the branch once it is pushed to `origin`\
   *[Manually linking a pull request or branch to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue#manually-linking-a-pull-request-to-an-issue-using-the-pull-request-sidebar)*

<details><summary>Pull request</summary>

4. Create a pull request listing the modifications and the issues they relate to.\
   *[Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword)*
5. Review and merge the pull request. A workflow is automatically triggered on merge to perform a release build.\
   *[Merging a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/merging-a-pull-request#merging-a-pull-request)*
6. Once the triggered workflow has completed successfully the branch associated with the pull request can be deleted in `origin`
   and `local`.
7. Close as `completed` any related issues if not associated with the pull request.

</details>

<details><summary>Publish release</summary>

8. Update the documentation and publish to GitHub pages.
9. Update the Change Log README files for any changed packages, then commit and push the changes.\
   a. Follow the steps in `Pull request`\
   b. Create a new tag on the `main` branch for the last commit and push all tags to `origin`\
   c. Create a draft release using the new tag and generate the release notes.
10. Publish the release. A workflow is automatically triggered on publish to upload any new package versions to NuGet.

</details>

---

### Local branches
```powershell
# Create a branch
git branch -c main [branch-name] # based on main
git switch [branch-name]         # switch to new branch

# Pull merged changes
git switch main    # switch to main
git pull --ff-only # pull the changes from origin

# Delete a branch
git branch # show local branches
git branch --delete [branch-name]
git status
```

### Release tags
~~~powershell
# Create a tag
git switch main        # switch to main
git tag -a [vYYYY.M.*] # name release
git push --follow-tags # push tag to origin

# Delete a tag
git tag -d [tag-name]
~~~