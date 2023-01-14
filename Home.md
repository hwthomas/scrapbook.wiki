Welcome to the scrapbook wiki!

The mono version of msbuild (16.10.1.31701) is run from a script in `/usr/bin` which  
in turn calls `mono /usr/lib/mono/msbuild/15.0/bin/MSBuild.dll`;  


if `dotnet-sdk-5.0` is installed, `dotnet msbuild --version` prints `MSBuild version 16.11.0.36601 for .NET` , and     

if `dotnet-sdk-6.0` is installed, `dotnet msbuild --version` prints `MSBuild version 17.0.0 for .NET`  

Issue #104?

Non-fatal exceptions thrown when running dotdevelop  

Steps taken to reproduce the issue  

Start the latest version of dotdevelop from the command line with `mono main/build/bin/MonoDevelop.exe --no-redirect`
