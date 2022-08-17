Welcome to the scrapbook wiki!

The mono version of msbuild (16.10.1.31701) is run from a script in `/usr/bin` which in turn calls `mono /usr/lib/mono/msbuild/15.0/bin/MSBuild.dll`;  
dotnet also includes a later version of msbuild (16.11.0.36601) which can be invoked with `dotnet msbuild` (eg `dotnet msbuild -version`).
Now that .net6.0 is released, `dotnet msbuild -version` prints msbuild version 17.0  

I couldn't agree more!  However, what *might* once have been a clean interface between the MonoDevelop GUI (which I still like) and all the external tools (msbuild, nuget, git, nunit etc) has deteriorated over the years, and is probably now unmaintainable. Building a new IDE from scratch is very appealing, but a working version of DotDevelop for .net5ff would still be a big help.
   
  
