The [KevinDHeath.github.io](https://github.com/KevinDHeath/KevinDHeath.github.io) repository is used to deploy
the documentation to GitHub Pages.

These tasks need to be performed before publishing a new release:

---

<details><summary>Preparing Help documentation</summary>

> ⚠️ Sandcastle Help File Builder (SHFB) is used to generate the packages help,
see [Installation Instructions](https://github.com/EWSoftware/SHFB/releases)
for details on how to install it.\
The [Resolve Third-Party Reference Links](https://github.com/KevinDHeath/NuGetPackages/tree/main/src/Tools/ResolveThirdPartyReferenceLinks#resolve-third-party-reference-links)
custom component must also be built and deployed one time.

1. In the `NuGetPackages` repository make sure all necessary `docs/*.shfbproj` projects have been built.
2. In the `KevinDHeath.github.io` repository:
   1. Run the `./tools/shfbImport.ps1` script for `nuget` *and\or* `shfb`to import the regenerated output.
   2. Run the `./tool/shfbOverlay.ps1` script to overlay the customized files for all SHFB projects.
   3. The [Testing](https://github.com/KevinDHeath/KevinDHeath.github.io/tree/main/tools#testing)
   section has information on testing the modifications before deploying.

<!---
To fully test the generated help you will need to configure a local web site in Internet Information Services (IIS) Manager.

- Run `inetmgr.exe`:
  - Add an Application Pool: `Documentation`\
  `.NET CLR=v4.0, Managed Pipeline=Integrated`
  - Add a Website named: `Documentation`\
  `Application pool=Documentation, Physical path=C:\Temp\Documentation, Binding Type=http, Port=8080`
  - Set IIS Authentication:\
  `Anonymous Authentication=Disabled, Windows Authentication=Enabled`
- In Windows Explorer:
  - Grant normal permissions to the `C:\Temp\Documentation` folder for the local user: `IIS APPPOOL\Documentation`.
--->

<details><summary>CSS Customizations</summary>

`tools/css`
1. **bulma.css** `@import "../../css/bulma/v100/bulma.min.css";` *Imports the minimized version*
2. **font-awesome.min.css** `@import "../../css/font-awesome/v611/css/font-awesome.min.css";`
3. **presentationStyle.css** `@import "../../css/shfb.css";` *Imports the SHFB presentationStyle.css and defines the modifications*

</details>

<details><summary>HTML Customizations</summary>

`tools/nuget/html`
1. **R_Project_NuGetPackages.htm**
   1. Add the following paragraphs *before* and *after* the `Namespaces` table:
~~~html
          <p>This site contains technical information about the .NET Helper packages available on
            <a href="https://www.nuget.org/packages?q=owner:KevinDHeath id:helper id:common&sortby=created-desc" target="_blank">NuGet</a>.</p>

            <p><strong>Note:</strong> The documentation for the other packages can be found at
              <a href="../../shfb/index.html">WPF Packages.</a></p>
~~~

`tools/shfb/html`
1. **9488fab8-02de-4046-a582-c44f4c2a945f.htm** *(Introduction.aml)*
   1. Remove: `<meta name="Description" content="info." />`
   2. Replace: `<h1>Components</h1>` *with* `<h1>Introduction</h1>`
   3. Add `<td nowrap>` to 1st row left column of the `Components` table.
   4. Add the following paragraphs *before* and *after* the `Components` table:
```html
            <p>This site contains technical information about the Windows Presentation Foundation (WPF) packages available on
              <a href="https://www.nuget.org/packages?q=owner:KevinDHeath id:wpf&sortby=created-desc" target="_blank">NuGet</a>.</p>

            <p><strong>Note:</strong> The documentation for the other packages can be found at
              <a href="../../nuget/index.html">.NET Helper Packages.</a></p>
```
2. **e6e60a0c-f708-479e-bc65-bcdc99253c7b.htm** *(Themes/_Overview.aml)*
   1. In `Dictionary Dependencies` table sub-headings *[Common.Wpf.Resources]* and *[Common.Wpf.Controls]* add `<td class="thin is-info">`
   2. For all others in `Dictionary Dependencies` add `<td class="thin">`

</details>

</details>

---

<details><summary>Preparing Code coverage reports</summary>

1. Submit the 🚥 Run Tests action in the `NuGetPackages` repository and download the `NuGetPackages-UnitTests` artifact.
2. Copy the `TestResults` folder from the zip file to the `NuGetPackages` repository `tests/Unit` folder.
3. Run the `./tools/ccrgImport.ps1.ps1` script in the `KevinDHeath.github.io` repository to import the regenerated results.
4. Modify the `index.html` files to remove the unwanted elements *(see HTML Customizations)*.

<details><summary>HTML Customizations</summary>

`code/[project]/html/index.html`

1. Remove the Sponsor and Star buttons `<h1>Summary - XXX.Tests</h1>`
2. Remove the Method coverage *(only available for sponsors)*
```html
<div class="card">
<div class="card-header">Method coverage</div>
<div class="card-body">
<div class="center">
<p>Feature is only available for sponsors</p>
<a class="pro-button" href="https://reportgenerator.io/pro" target="_blank">Upgrade to PRO version</a>
</div>
</div>
</div>
```
3. Comment out the invalid CDATA block inside the Style section
```html
        /*<![CDATA[*/
        /*]]>*/
```

</details>

</details>

---