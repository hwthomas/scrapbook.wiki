Welcome to the scrapbook wiki!

This is just to confirm that this issue is not confined to debian - the same occurs on ubuntu, fedora and Arch.

Using the current ``main`` branch (@ecbe8d3), ``dotdevelop`` crashes consistently with a SIGSEGV.  

Eg - open the (fairly complex) Solution https://github.com/dotdevelop/xwt   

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

I was going to raise a new Issue, but then noticed the same problem, together with further investigations, tucked away as if it was a debian buster/sid issue. 


