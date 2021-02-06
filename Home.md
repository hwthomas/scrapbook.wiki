Welcome to the scrapbook wiki!

Using the current ``main`` branch, ``dotdevelop`` crashes with a SIGSEGV in some circumstances.  

For example, open the Solution https://github.com/dotdevelop/xwt or https://github.com/mono/xwt  

The solution can be loaded, and all packages restored, but if the Solution pad is opened (by hovering the mouse over it or clicking on it) the crash occurs. Disabling the Version Control Git support extension from the Tools menu allows the Solution pad to be opened and the Xwt TestApps project to be edited and run without problem.  

Simple projects such as a Gtk# "Hello World" test (.Net Framework 4.7.2) work OK even with the Version Control extension enabled.  

No further investigation has been done yet.



