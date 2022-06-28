Checks on markdown formatting
# Header 1
## header 2
### header 3

>Quoted text

**bold** text with inline `code` fragment.  End line with 2 spaces  
To get a newline

Looking at the history of the MonoDevelop InstrinsicFunctions (https://github.com/dotdevelop/dotdevelop/commits/main/main/src/core/MonoDevelop.Core/MonoDevelop.Projects.MSBuild/IntrinsicFunctions.cs) they were re-imported from MSBuild on Sep 22 2017 and remained unchanged until an extra function `String::Copy` was added in `IntrinsicFunctions.Extensions.cs` at the same time that the `cachedIntrinsicFunctions` Dictionary was added on Sep 18 2019, just before Microsoft stopped supporting MonoDevelop.  As far as I can tell, this `Copy` function is not called anywhere in the MonoDevelop code, and as it hasn't found its way into the dotnet/msbuild IntrinsicFunctions either, I've left it out of the (minimal) code for `IntrinsicFunctions` in the PR (by deleting `IntrinsicFunctions.Extensions.cs`).  

I've added a block comment at the header of the file to clarify all this, in case any changes are needed sometime.

The only other approach to caching at runtime is to re-import the current `dotnet/msbuild/IntrinsicFunctions` you referenced, and try and keep these up-to-date, though this doesn't seem a good 'future-proof' way.  

The `vs16.10`, `vs16.11`, and `vs17.0` branches are all the same, based on the commit on 17 Dev 2020, but there have been some recent changes for the `vs17.1` `vs17.2` and `main` branches.  Hope this clarifies the PR a bit.