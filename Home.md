Welcome to the scrapbook wiki!


This version of msbuild (16.10.1.31701) is run from a script in `/usr/bin` which in turn calls `mono /usr/lib/mono/msbuild/15.0/bin/MSBuild.dll`;  
dotnet also includes a later version of msbuild (16.11.0.36601) which can be invoked with `dotnet msbuild` (eg `dotnet msbuild -version`).
Now that .net6.0 is released, `dotnet msbuild -version` prints msbuild version 17.0

Sorry not to have replied sooner, but I was away much longer than expected.  

@gluckez I hope you've now been able to access the discord dotdevelop page. Porting the UI to gtk3 is certainly one of the long-term aims of DotDevelop, but perhaps a vary ambitious one at this stage? Quite a lot of the more recent UI has already been written using Xwt, which, as well as the current Gtk2 backend, has backends for Gtk3 (see https://github.com/dotdevelop/xwt) and GtkSharp (https://github.com/GtkSharp/GtkSharp),  so perhaps this could be a better starting point?

I think that the most important area initially is getting DotDevelop to create/read in/build net5.0+ projects.  I've just opened Issue #74 which details one of the main problems preventing this happening at the moment.  Any help fixing this would be very welcome.  
I've also submitted a small PR which extends the 'New Project' menus, etc so that net5.0+ TargetFrameworks can be *selected*, (but don't yet progress beyond the project creation page!).

Although (on the discord page) @tommih has described https://github.com/roslynpad/roslynpad as a possible alternative, I think that MSBuild will be the main build tool for some time (and it is being actively worked on for the latest net6.0/net7.0 frameworks - see https://github.com/dotnet/msbuild/) so getting a better understanding of this area of the DotDevelop code would still be my main priority.  

Currently, DotDevelop will not build if net6.0 is installed.  I've not looked at what is involved in fixing this, but it would be very useful to see what is required, and document what needs to be done if it's more than trivial.  

 

**New DotDevelop Issue draft**

NETCoreApp projects: some project Properties are not being evaluated

If a netcoreapp3.1 project is created (either using DotDevelop "New Project" or via `dotnet new`), the `TargetFrameworkIdentifier`, `TargetFrameworkVersion`, and `TargetFrameworkMoniker` properties are not being evaluated, and instead retain their Unevaluated values such as    `([MSBuild]::GetTargetFrameworkIdentifier('$(TargetFramework)'))`.  

This can be seen by opening and selecting the project in Solution Explorer, right-clicking and selecting 'Options', then clicking on 'General'
to display the Target framework value.  
Alternatively, set a breakpoint at `main/src/core/MonoDevelop.Core/MonoDevelop.Projects/DotNetProject.cs #2077` when reading in a NETCoreApp project, and use the debugger to examine `msproject.EvaluatedProperties [126]` etc.  
  
Failure to evaluate these properties appears to be behind a number of other current problems with `netcoreapp` and `net5.0+` projects in DotDevelop.  
  
**Steps taken to debug the issue**  

When a new NETCoreApp project is created in DotDevelop, a new `MSBuildProject p` is created asynchronously (at MonoDevelop.Projects.Extensions.ProjectTypeNode.cs #48) and then evaluated (`p.Evaluate ();  at #71`).  Properties are evaluated in `EvaluateProperty` (MonoDevelop.Projects.MSBuild/MSBuildEvaluationContext.cs #556) and if the code is traced when the property value contains the string `GetTargetFrameworkIdentifier` it eventually fails at `ResolveMember (#1034)` when key value `GetTargetFrameworkIdenfifier` cannot be found in the `Dictionary cachedIntrinsicFunctions` retrieved from the MSBuild static class `IntrinsicFunctions` (see https://github.com/dotnet/msbuild/blob/vs16.10/src/Build/Evaluation/IntrinsicFunctions.cs)  

DotDevelop has been built with MSBuild Version 16.10, which (since version vs16.7) contains `internal static string GetTargetFrameworkIdentifier (string tfm)`, so it appears that it *should* be there. `main/src/core/MonoDevelop.Core/MonoDevelop.Core.csproj` has the correct HintPath for `Microsoft.Build.dll`, but perhaps an earlier version is being picked up from somewhere?

**Extend 'New Project' menus for net5.0+ projects**

Extend menu limits for NETCoreApp projects so that net5.0+ TargetFrameworks can be created.  This also updates the `TargetFrameworkMoniker.GetShortFrameworkIdentifier` code so that netcoreapp2.1/3.1 differ from net5.0/6.0+ (see https://docs.microsoft.com/en-us/dotnet/standard/frameworks#supported-target-frameworks).

Note that although this allows net5.0+ projects to be selected, these do not currently work (see Issue #?)


  

 


