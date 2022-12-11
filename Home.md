Welcome to the scrapbook wiki!

The mono version of msbuild (16.10.1.31701) is run from a script in `/usr/bin` which  
in turn calls `mono /usr/lib/mono/msbuild/15.0/bin/MSBuild.dll`;  


if `dotnet-sdk-5.0` is installed, `dotnet msbuild --version` prints `MSBuild version 16.11.0.36601 for .NET` , and     

if `dotnet-sdk-6.0` is installed, `dotnet msbuild --version` prints `MSBuild version 17.0.0 for .NET`



Property evaluation fails when net6.0+ installed

With `dotnet-sdk-6.0` or `dotnet-sdk-7.0` installed, evaluating property `MSBuildVersion` fails (multiple times) with:-    

    ERROR [2022-12-10 10:22:37Z]: MSBuild property evaluation failed: [MSBuild]::VersionGreaterThanOrEquals($(MSBuildVersion), '17.0')  
    System.Reflection.TargetInvocationException: Exception has been thrown by the target of an invocation. ---> System.FormatException:  
    Version string was not in a correct format.  















