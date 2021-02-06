Welcome to the scrapbook wiki!


Using the current ``main`` branch, ``dotdevelop`` crashes with a SIGSEGV in some circumstances.  

For example, open the Solution https://github.com/dotdevelop/xwt  

The solution can be loaded, and all packages restored successfully, but if the Solution pad is opened the crash occurs. Disabling the Version Control Git support extension from the Tools menu allows the Solution pad to be opened and the Xwt TestApps project to be edited and run without problem.  

Simple projects such as a Gtk# "Hello World" test (.Net Framework 4.7.2) work OK even with the Version Control extension enabled.  
  
    $ dotnet --info
    .NET Core SDK (reflecting any global.json):
     Version:   3.1.403
    Host (useful for support):
      Version: 3.1.9
    .NET Core runtimes installed:
      Microsoft.NETCore.App 2.2.8  
      Microsoft.NETCore.App 3.1.9  


No further investigation has been done yet.



