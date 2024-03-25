Automated tests are a great way to ensure that the application code does what its authors intend.

---

A ***unit test*** is a test that exercises individual software components or methods, also known
as a "unit of work." Unit tests should only test code within the developer's control. They do not test
infrastructure concerns such as interacting with databases, file systems, and network resources.

<details><summary>Unit testing</summary>

[Unit testing best practices](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

A _unit test_ helps write simpler, readable code and provides a means of verification for refactoring efforts. Test Driven Development _(TDD)_ is when you write a _unit test_ before the code it's meant to check.
- [Test Driven Development](https://deviq.com/practices/test-driven-development)
- [About xUnit.net](https://xunit.net/)
- [Fluent assertions](https://fluentassertions.com/tips/)
- [How to unit test Internal classes in .NET Core](https://anthonygiretti.com/2018/06/27/how-to-unit-test-internal-classes-in-net-core-applications/)

Dependencies:\
&nbsp;[FluentAssertions](https://www.nuget.org/packages/FluentAssertions)\
&nbsp;[Xunit.SkippableFact](https://www.nuget.org/packages/Xunit.SkippableFact)

---

**Generating a Code Coverage report**

Code coverage is a measurement of the amount of code that is run by unit tests - either lines, branches, or methods.

- [Use code coverage for unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-code-coverage)
- [Code coverage report generator](https://reportgenerator.io/getstarted)
- [Code Coverage Metrics](https://dunnhq.com/posts/2023/code-coverage-metrics/)

> _The code coverage feature in Visual Studio is only available with the Enterprise edition._

Dependencies:\
&nbsp;[ReportGenerator](https://www.nuget.org/packages/ReportGenerator)
- [ReportGenerator Settings](https://github.com/danielpalme/ReportGenerator/wiki/Settings)
- [ReportGenerator Usage](https://reportgenerator.io/usage)

To install or update the ReportGenerator package as a global .NET tool use  the following `powershell` commands:
```powershell
dotnet tool list --global
dotnet tool install --global dotnet-reportgenerator-globaltool

dotnet tool update --global dotnet-reportgenerator-globaltool
reportgenerator -help
```
&nbsp;
> Run the following commands from the Unit Test project directory.

To run the tests with no build and generate a HTML coverage report:
```powershell
dotnet test --collect:"XPlat Code Coverage" --no-build
reportgenerator -reports:TestResults\*\coverage.cobertura.xml -targetdir:TestResults\reports\html
```
\
See [Report Generator Code Coverage - Build process](https://github.com/KevinDHeath/KevinDHeath.github.io/blob/main/README.md) for instructions on generating the coverage reports with **history**.\
\
To generate a coverage report with increased crap score threshold:\
_(v5.2.1: the default is 15)_
```powershell
reportgenerator -reports:TestResults\*\coverage.cobertura.xml -targetdir:TestResults\reports\html --riskHotspotsAnalysisThresholds:metricThresholdForCrapScore=26
```
\
To generate a coverage report with increased cyclomatic complexity threshold:\
_(v5.2.0: the default is 30)_
```powershell
reportgenerator -reports:TestResults\*\coverage.cobertura.xml -targetdir:TestResults\reports\html --riskHotspotsAnalysisThresholds:metricThresholdForCyclomaticComplexity=36
```

</details>

---

An ***integration test*** differs from a unit test in that it exercises two or more software
components' ability to function together, also known as their "integration." These tests operate on a broader
spectrum of the system under test, whereas unit tests focus on individual components. Often, integration tests
do include infrastructure concerns.

<details><summary>Integration testing</summary>

There are 3 types of integration testing projects:
- Controls - Custom controls for the user interface application.
- MVVM - Core component to provide data and services for the user interface application.
- WPF User Interface - used to test the functionality of the `WPF` packages.

Dependencies:\
&nbsp;[Microsoft.Extensions.DependencyInjection](https://www.nuget.org/packages/Microsoft.Extensions.DependencyInjection)\
&nbsp;[kdheath.Common.Core](https://www.nuget.org/packages/kdheath.Common.Core)\
&nbsp;[kdheath.Wpf.Controls](https://www.nuget.org/packages/kdheath.Wpf.Controls)\
&nbsp;[kdheath.Wpf.Resources](https://www.nuget.org/packages/kdheath.Wpf.Resources)

---

**WPF User Interface**

This is based on the 'Navigation MVVM' tutorial by _[Singleton Sean](https://github.com/SingletonSean)_ and demonstrates how to combine navigation operations via the composite design pattern.
- [WPF Navigation](https://www.youtube.com/watch?v=N26C_Cq-gAY&list=PLA8ZIAm2I03ggP55JbLOrXl6puKw4rEb2) <sub><sup>_(YouTube)_</sup></sub>
- [WPF Tutorials](https://github.com/SingletonSean/wpf-tutorials/tree/master/NavigationMVVM) <sub><sup>_(GitHub)_</sup></sub>
- [WPF UI Workshops](https://github.com/SingletonSean/wpf-ui-workshops/tree/master) <sub><sup>_(GitHub)_</sup></sub>

</details>

---

***System testing*** are types of tests where a tester evaluates the whole system against the specified requirements.

*End-to-end testing* (also known as [E2E testing](https://microsoft.github.io/code-with-engineering-playbook/automated-testing/e2e-testing/))
is a technique that verifies the functionality and performance
of an entire software application from start to finish by simulating real-world user scenarios and replicating
live data. Its objective is to identify bugs that arise when all components are integrated, ensuring that the
application delivers the expected output as a unified entity.

*Performance tests* evaluate how a system performs under a particular workload. These tests help to measure the
reliability, speed, scalability, and responsiveness of an application. For instance, a performance test can observe
response times when executing a high number of requests, or determine how a system behaves with a significant
amount of data. It can determine if an application meets performance requirements, locate bottlenecks, measure
stability during peak traffic, and more.

---