Welcome to the scrapbook wiki!

The mono version of msbuild (16.10.1.31701) is run from a script in `/usr/bin` which  
in turn calls `mono /usr/lib/mono/msbuild/15.0/bin/MSBuild.dll`;  


dotnet also includes a later version of msbuild (16.11.0.36601) which can be invoked with `dotnet msbuild` 

Now that .net6.0 is released, `dotnet msbuild -version` prints msbuild version 17.0  

@knocte thanks for your encouraging comment - it was much appreciated!  

However, I don't think that my PRs will help in any way with building DotDevelop from dotnet alone.  They involve code changes that simply update DotDevelop to handle `.net5.0` and `.net6.0` (and which weren't in place when MonoDevelop was archived), and all msbuild project files are still `.NETFramework 4.7.2` or `.NET Standard 2.0`.  

The mono version of msbuild (`which msbuild`) is run from a script in `/usr/bin` which in turn calls `mono /usr/lib/mono/msbuild/15.0/bin/MSBuild.dll`, so that  

With  
*  `dotnet-sdl-5.0` *or* `dotnet-sdk-6.0` installed, `msbuild --version` returns `Microsoft (R) Build Engine version 16.10.1 for Mono`  

whereas, with  
*  `dotnet-sdk-5.0` installed, `dotnet msbuild --version` returns `Microsoft (R) Build Engine version 16.11.0+0538acc04 for .NET`
*  `dotnet-sdl-6.0` installed, `dotnet msbuild --version` returns `Microsoft (R) Build Engine version 17.0.0+c9eb9dd64 for .NET`


