The [KevinDHeath.github.io](https://github.com/KevinDHeath/KevinDHeath.github.io) repository is used to deploy
the documentation to GitHub Pages.

These tasks that need to be performed before publishing a new release.

---

<details><summary>Prepare Help documentation</summary>

<details><summary>Prerequisites</summary>

> ⚠️ Sandcastle Help File Builder (SHFB) is used to generate the packages help,
see [Installation Instructions](https://github.com/EWSoftware/SHFB/releases)
for details on how to install it. The [Resolve Third-Party Reference Links](https://github.com/KevinDHeath/NuGetPackages/tree/main/src/Tools/ResolveThirdPartyReferenceLinks#resolve-third-party-reference-links)
custom component must also be built and deployed one time.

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
---

</details>

\
Steps:
1. In the `NuGetPackages` solution make sure all the Source and Tests projects have been build for the
   `Debug` configuration, then build both `*.shfbproj` projects in the `docs` folder.
2. Run the `ArtifactsCopy.ps1` script in the `KevinDHeath.github.io` repository `mods` folder to overlay the customized files.
3. Check the generated help web sites [.NET Helper Packages](http://localhost:8080/nuget) *and\or*
   [WPF Packages](http://localhost:8080/shfb) before preparing for deployment.
4. Run the `.\mods\PrepareHelp.ps1` script in the `KevinDHeath.github.io` repository for `nuget` *and\or* `shfb`
   to copy the previewed help ready for deployment.

<details><summary>CSS Customizations</summary>

**css folder**

1. Style sheet: **presentationStyle.css**
~~~css
/* My modifications */
.codeHeader { background-color: #87CEFA; } /* LightSkyBlue */
.menu-label { background-color: #FF8C00; padding: 5pt; } /* DarkOrange */
.quickLink { line-height: .75; }
.table td.thin { padding-top: 0em; padding-bottom: 0em; }
~~~

</details>

<details><summary>HTML Customizations</summary>

**html\shfb folder** *(WPF packages)*
1. Start page: **9488fab8-02de-4046-a582-c44f4c2a945f.htm**
~~~html
<h1>Introduction</h1>
~~~
- Modify package names in table to be nowrap and small
~~~html
   <td nowrap>
      <p><a href="N_Common_Wpf_Commands.htm" target="_self" rel="noopener noreferrer">Commands</a>
        <br /><small>Package: <strong>Wpf.Resources</strong></small></p>
   </td>
~~~
- Modify link to other site
~~~html
            <p><strong>Note:</strong> The Helper packages documentation for .NET applications can be found at
              <a href="../../nuget/index.html" target="_self" rel="noopener noreferrer">Helper
                Packages</a>.
~~~
2. Themes page: **e6e60a0c-f708-479e-bc65-bcdc99253c7b.htm**
~~~html
   <td class="thin>
   <td class="thin is-info"> (for sub-headings)
~~~

**html\nuget folder** *(Helper packages)*
1. Start page: **R_Project_NuGetPackages.htm**
~~~html
<h1>Introduction</h1>
          <p>This site contains technical information about the
            <a href="https://kevindheath.github.io/" target="_blank">kdheath</a> Helper packages available on
            <a href="https://www.nuget.org/packages?q=owner:KevinDHeath&sortby=created-desc" target="_blank">NuGet</a>.</p>
~~~
- Add link to other site:
~~~html
            <p><strong>Note:</strong> The Wpf packages documentation for .NET Windows Presentation Foundation applications
              can be found at <a href="../../shfb/index.html">WPF Packages.</a></p>
~~~

</details>

</details>

---

<details><summary>Prepare Code coverage reports</summary>

\
Steps:
1. Submit the `Run Tests` workflow in the `NuGetPackages` repository and download the `NuGetPackages-UnitTests` artifact.
2. Copy the `TestResults` folder from the zip file to the `NuGetPackages` repository `tests\Unit` folder.
3. Run the `.\mods\PrepareReports.ps1` script in the `KevinDHeath.github.io` repository to copy the files ready
   for deployment.
4. Modify the `index.html` files to remove the unwanted elements *(see HTML Customizations)*.

<details><summary>HTML Customizations</summary>

**html folder**
1. Index page: **index.html**

- Remove the Sponsor and Star buttons
```html
<h1>Summary - XXX.Tests</h1>
```
- Remove the Method coverage *(only available for sponsors)*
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
- Comment out the invalid CDATA block inside the Style section
```html
      /*<![CDATA[*/
      /*]]>*/
```

</details>

</details>

---