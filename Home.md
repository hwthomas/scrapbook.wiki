Welcome to the scrapbook wiki!

The situation has progressed now with the latest versions of mono, msbuild, and .NET5.0
On ubuntu 20.04 (and similarly on fedora) the software environment is:-

    dotnet --info ...  
      host 5.0.11
      sdk  5.0.403, 3.1.414
      run  5.0.11   3.1 414
      
    mono --version    6.12.0.147
    msbuild -version  16.10.1 for Mono.  

A simple netcoreapp3.1 project can be created with VS2019 or from the command line with ``dotnet new console --name=net31``, and this can be loaded, edited, and built successfully in dotdevelop.  This produces, in folder ``net31/bin/Debug/netcoreapp3.1`` an executable file ``net31``, and a dll file ``net31.dll`` which can be run from the command line with either ``mono net31.dll`` *or* ``dotnet net31.dll``.  

In order to debug it from dotdevelop, it is necessary to create a soft link in that folder with `ln -s net31.dll net31.exe` and the program can then be debugged as normal (thanks to @tommih for that discovery).  

More complex netcoreapp3.1 projects can also be built and debugged in dotdevelop - for example https://github.com/dotdevelop/xwt which has test apps for .NETFramework 4.7.2 (GtkTest) and netcoreapp3.1 (GtkSharpTest)  

For net5.0 projects, create a simple console project with ``dotnet new console --name=net50``.  When this is loaded into dotdevelop, the net50/obj/project.assets.json file is overwritten, so that ``targets`` and ``frameworks`` entries are shown as ``.NETFramework, Version = 5.0`` instead of ``net5.0``.  However, with the project still loaded, 
  
  
  
  



This version of msbuild is run from a script in `/usr/bin` which in turn calls `mono /usr/lib/mono/msbuild/15.0/bin/MSBuild.dll`;  
dotnet also includes a later version of msbuild which can be invoked with `dotnet msbuild` (eg `dotnet msbuild -version`).

