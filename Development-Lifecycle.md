The software development lifecycle (SDLC) is the cost-effective and time-efficient process that development teams
use to design and build high-quality software.

## Implement and Maintain

1. When an issue is created assign it to a contributor.\
   *[Creating an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-an-issue#creating-an-issue-from-a-repository)*
2. The contributor should create a `local` branch to make the changes in and give it a meaningful name.\
   *When working in the branch just use commit to allow squashing before pushing the branch to* `origin`\

```powershell
# Create a branch
git branch                       # show local branches
git branch -c main [branch-name] # create branch based on main
git switch [branch-name]         # switch to new branch

git branch -b [new-name]         # change current branch name
git branch --delete [name]       # change branch name
```
---

<details><summary>Pull requests</summary>

3. Create a pull request listing the modifications and the issues they relate to.\
   *[Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword)*,
   *[Manually linking a pull request or branch to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue#manually-linking-a-pull-request-to-an-issue-using-the-pull-request-sidebar)*
4. Review and merge the pull request. A workflow is automatically triggered on merge to perform a release build.\
   *[Merging a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/merging-a-pull-request#merging-a-pull-request)*
5. Once the triggered workflow has completed successfully the branch associated with the pull request can be deleted in `origin`
   and `local`.
6. Close as `completed` any related issues if not associated with the pull request.

```powershell
# Pull merged changes
git status         # show the working tree status
git switch main    # switch to main
git pull --ff-only # pull the changes from origin
```

</details>

---

<details><summary>Publish release</summary>

7. Prepare the [documentation](Documentation) and publish to GitHub pages.
8. Update the Change Log README files for any changed packages, then commit and push the changes.\
   a. Follow the steps in `Pull requests`\
   b. Create a new tag on the `main` branch for the last commit and push all tags to `origin`\
   c. Create a draft release using the new tag and generate the release notes.
9. Create and publish the release. A workflow is automatically triggered on publish to upload any new package versions to NuGet.

~~~powershell
# Create a tag
git switch main        # switch to main
git tag                # show existing tags
git tag -a vYYYY.M.*   # create tag (opens editor)
git push --follow-tags # push annotated tags to origin

# Delete a tag
git tag -d [tag-name]
~~~

</details>

---