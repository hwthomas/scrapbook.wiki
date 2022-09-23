Welcome to the scrapbook wiki!

The mono version of msbuild (16.10.1.31701) is run from a script in `/usr/bin` which in turn calls `mono /usr/lib/mono/msbuild/15.0/bin/MSBuild.dll`;  
dotnet also includes a later version of msbuild (16.11.0.36601) which can be invoked with `dotnet msbuild` (eg `dotnet msbuild -version`).
Now that .net6.0 is released, `dotnet msbuild -version` prints msbuild version 17.0  

New Project Wizard hangs when creating a new `.net5.0` or `.net6.0` project  

**Steps to reproduce**  

From File=>New_Solution page, choose a `.NET Core App` template for the new project 