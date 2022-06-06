Welcome to the scrapbook wiki!


This version of msbuild (16.10.1.31701) is run from a script in `/usr/bin` which in turn calls `mono /usr/lib/mono/msbuild/15.0/bin/MSBuild.dll`;  
dotnet also includes a later version of msbuild (16.11.0.36601) which can be invoked with `dotnet msbuild` (eg `dotnet msbuild -version`).
Now that .net6.0 is released, `dotnet msbuild -version` prints msbuild version 17.0

New DotDevelop Issue draft

Some netcoreapp3.1 project Properties are not evaluated correctly

If a netcoreapp3.1 project is created (either using DotDevelop "New Project" or via `dotnet new`), the TargetFrameworkIdentifier, TargetFrameworkVersion, and TargetFrameworkMoniker properties are not being evaluated, and instead retain their Unevaluated values such as    "([MSBuild]::GetTargetFrameworkIdentifier('$(TargetFramework)'))".  

This can be seen by opening and selecting the project in Solution Explorer, right-clicking and selecting 'Options', then clicking on 'General'
to display the Target framework value.  
Failure to evaluate these properties appears to be behind a number of other current problems with `netcoreapp` and `net5.0+` projects in DotDevelop.  
  
**Steps taken to debug the issue**  



