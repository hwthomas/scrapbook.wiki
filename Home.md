Welcome to the scrapbook wiki!

The mono version of msbuild (16.10.1.31701) is run from a script in `/usr/bin` which  
in turn calls `mono /usr/lib/mono/msbuild/15.0/bin/MSBuild.dll`;  


if `dotnet-sdk-5.0` is installed, `dotnet msbuild --version` prints `MSBuild version 16.11.0.36601 for .NET` , and     

if `dotnet-sdk-6.0` is installed, `dotnet msbuild --version` prints `MSBuild version 17.0.0 for .NET`   


```
suggestions from an insider (sender is known, but i don't want to make her/him public):

    For the editor layer I would recommend switching back to an older version and start from there.
    The visual studio infrastructure is not required and a problem
```

Note that in `main/external/vs-editor-api/README.md` it states - 
``` 
# WARNING! THIS BRANCH IS A STUB
  its intended to compile, NOT TO WORK at this time
  it contains Microsoft Visual Studio Editor API resolved over Mono.Xwt-Stubs  
```

