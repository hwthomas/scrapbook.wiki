Checks on markdown formatting
# Header 1
## header 2
### header 3

>Quoted text

**bold** text with inline `code` fragment.  End line with 2 spaces  
To get a newline

Looking at the history of the MonoDevelop InstrinsicFunctions (https://github.com/dotdevelop/dotdevelop/commits/main/main/src/core/MonoDevelop.Core/MonoDevelop.Projects.MSBuild/IntrinsicFunctions.cs) they were re-imported from MSBuild on Sep 22 2017 and remained unchanged until a extra function `String::Copy` was added in `IntrinsicFunctions.Extensions.cs` at the same time that the `cachedIntrinsicFunctions` Dictionary was added on Sep 18 2019, just before Microsoft stopped supporting MonoDevelop.  As far as I can tell, this `Copy` function is not called anywhere in the MonoDevelop code, and as it hasn't found its way into the dotnet/msbuild IntrinsicFunctions either, I've left it out of the code for `IntrinsicFunctions` in the PR (by deleting `IntrinsicFunctions.Extensions.cs`).  

The only other approach to caching at runtime was to re-import the current `dotnet/msbuild/IntrinsicFunctions` you referenced (which haven't changed since the `vs16.9` branch)