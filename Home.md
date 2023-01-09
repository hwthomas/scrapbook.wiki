Welcome to the scrapbook wiki!

The mono version of msbuild (16.10.1.31701) is run from a script in `/usr/bin` which  
in turn calls `mono /usr/lib/mono/msbuild/15.0/bin/MSBuild.dll`;  


if `dotnet-sdk-5.0` is installed, `dotnet msbuild --version` prints `MSBuild version 16.11.0.36601 for .NET` , and     

if `dotnet-sdk-6.0` is installed, `dotnet msbuild --version` prints `MSBuild version 17.0.0 for .NET`  

@Molytho This is really useful work!  It's always a problem to keep up with ongoing developments in submodules, and from what I've seen recently ([Issue 205](https://github.com/mono/mono-addins/issues/205), [206](https://github.com/mono/mono-addins/issues/206)), it looks as if mono-addins should (soon) work with net6/netstandard2.0.  These issues are still being worked on, so it may be worth waiting to see how they get resolved before updating the `dotdevelop/mono-addins` fork.  However, you have checked that it's straightforward to fix the dotdevelop build once `mono-addins` have been updated.

I'm also wondering if, instead of rebasing the 3 commits that @lytico has added to the current detached HEAD (@7ac9608) it may be more transparent to change the commit used for the submodule to that of the latest [mono/mono-addins](https://github.com/mono/mono-addins) one, and then create a branch (eg dotdevelop) just for these 3 commits.  That would save adding the 156 commits from the mono repo to the forked one, which would now have just the 3 new ones.  It still means that the fork has to be updated in synchronism with a dotdevelop PR, but the history should be more obvious, I think.


