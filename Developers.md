## Target Platform
**Testing.Commons** is a .Net library.
It is developed in C# in Visual Studio 2017 targeting the 4.0 version of the framework and netstandard 1.1.

In theory, it should run in every platform that supports the .Net Framework as it is "pure" .Net (no explicit Interop, P/Invoke or OS function calls).

However, the _netstandard_ version of the library has dropped support fro several features that have changed drastically: configuration, web and serialization.

## Build sources
Building the library is as simple as getting the latest source code from the repository and from a _Powershell_ prompt that contains (a _netcore_-enabled version of) .Net framework _MsBuild.exe_ in the path, invoke:

``` console
path_to_source_code\build.ps1
```

and the built binaries and XML documentation can be copied from `path_to_source_code\release` into the folder that contains dependencies for your solution.

## Get the binaries
Binaries are distributed as _NuGet_ packages from the official live feed: [Testing.Commons](https://www.nuget.org/packages?q=testing.commons).

![Testing.Commons Nuget](img/Testing.Commons.NuGet.png)
![Testing.Commons.NUnit Nuget](img/Testing.Commons.NUnit.NuGet.png)
![Testing.Commons.ServiceStack Nuget](img/Testing.Commons.ServiceStack.NuGet.png)

### Strong naming
I took the decision of not strong-naming any of the assemblies, as I think strong-naming causes more trouble than anything with NuGet.<br/>
In quite a few years of .NET development I have been able to dodge the need to strong name my assemblies; I suggest you do the same. 

[Documentation from Microsoft](https://github.com/dotnet/corefx/blob/master/Documentation/project-docs/strong-name-signing.md#1-microsoft-strong-names-their-assemblies-should-i) suggests to revert to strong-naming only when strictly necessary and those scenarios are rare enough to not provide general support.<br/>
However, even for those edge cases, there is a workaround: use the [StrongNamer](https://www.nuget.org/packages/StrongNamer/) Nuget package in those strong-named projects of yours that reference any of the _Testing.Commons_ packages.
