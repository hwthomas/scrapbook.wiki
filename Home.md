Welcome to the scrapbook wiki!

The situation has progressed now with the latest versions of mono, msbuild, and .NET5.0
On ubuntu 20.04 (and similarly on fedora) the software environment is:-

    dotnet --info ...  
      host 5.0.11
      sdk  5.0.403, 3.1.414
      run  5.0.11   3.1 414
      
    mono --version    6.12.0.147
    msbuild -version  16.10.1 for Mono.  

A simple netcoreapp3.1 project can be created with `dotnet new console --name=net31`, and this can be loaded, edited, and built successfully in dotdevelop.  



This version of msbuild is run from a script in `/usr/bin` which in turn calls `mono /usr/lib/mono/msbuild/15.0/bin/MSBuild.dll`;  
dotnet also includes a later version of msbuild which can be invoked with `dotnet msbuild` (eg `dotnet msbuild -version`).

