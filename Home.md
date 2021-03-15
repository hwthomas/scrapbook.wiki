Welcome to the scrapbook wiki!

Fails when checking out a repo which has submodules, with error   
``Version control operation failed: '/home/hwt/Projects/lg-nb' exists and is not an empty directory``

Reproduction steps  

Checkout a repo with a submodule (eg https://github.com/dotdevelop/libgit2sharp.nativebinaries )

Actual behavior

    Checking out /home/hwt/Projects/lg-nb...

    Cloning…
    Checking out repository at '/home/hwt/Projects/lg-nb'
    Receiving and indexing objects...
    
    ...Checking out file 'libgit2'
    ...
    
    Cloning submodules…
    Checking out submodule at 'libgit2'…
    Checking out repository at '/home/hwt/Projects/lg-nb'
    
    Version control operation failed: '/home/hwt/Projects/lg-nb' exists and is not an empty directory



Version of dotdevelop @bb090e816dbe

Operating system(s) tested; .NET runtime tested

Arch

.NET Core SDK Version: 3.1.403

