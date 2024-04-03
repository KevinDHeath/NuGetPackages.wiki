
<details><summary>.NET Build</summary>

This internal reusable workflow is called by other actions. It can also be manually initiated.

![dotnet](_img/wf-build.png)

</details>

---

<details><summary>Run Tests</summary>

The 🚥 Run Tests action is manually initiated anytime the coverage reports need to be produced.
The `PowerShell` script can also be run locally to check for any failures before pushing changes to GitHub.\
See the [Testing > Code coverage reports](Testing) section for instructions on using the ReportGenerator tool locally.

![tests](_img/wf-run-tests.png)

</details>

---

<details><summary>Event triggers</summary>

The ♾️ [Pull Request Merge](https://github.com/KevinDHeath/NuGetPackages/actions/workflows/merge.yml) and
📦 [Publish Packages](https://github.com/KevinDHeath/NuGetPackages/actions/workflows/publish.yml) actions
are initiated by repository events.

![dotnet](_img/wf-triggers.png)

</details>


---

**Referenced Actions**
- [actions/checkout](https://github.com/marketplace/actions/checkout)
- [actions/upload-artifact](https://github.com/marketplace/actions/upload-a-build-artifact)
- [danielpalme/ReportGenerator-GitHub-Action](https://github.com/marketplace/actions/reportgenerator)

**:x: No longer used**
- [actions/setup-dotnet](https://github.com/marketplace/actions/setup-net-core-sdk) *(default .NET version is now 8.0.x)*
- [tj-actions/branch-name](https://github.com/marketplace/actions/branch-names) *(use `github.ref_name` instead)*

**Notes**
> *February 7, 2024 - Updated actions for Node.js 20*\
See [Transitioning from Node 16 to Node 20](https://github.blog/changelog/2023-09-22-github-actions-transitioning-from-node-16-to-node-20/)
for more information.