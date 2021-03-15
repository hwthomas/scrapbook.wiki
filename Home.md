Welcome to the scrapbook wiki!

Fails when checking out a repo which has submodules, with error   
``Version control operation failed: '/home/hwt/Projects/lg-nb' exists and is not an empty directory``

**Reproduction steps**  

Checkout a repo with a submodule (eg https://github.com/dotdevelop/libgit2sharp.nativebinaries ) to local dir `Projects/lg-nb`  

**Actual behavior**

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


**Environment**

dotdevelop @bb090e816dbe

Operating system(s) tested:-  linuxmint, Arch  
.NET runtime tested 3.1.12    
.NET Core SDK Version: 3.1.406  

**Notes**  
  
The top-level repo is cloned OK, and an empty directory ``Projects/libgit2`` created for the submodule  
However, the error message refers to the top-level directory (``Projects/lg-nb``) rather than (``Projects/lg-nb/libgit2``) as the non-empty directory.  

