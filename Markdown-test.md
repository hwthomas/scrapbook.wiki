Checks on markdown formatting
# Header 1
## header 2
### header 3

>Quoted text

**bold** text with inline `code` fragment.  End line with 2 spaces  
To get a newline

Update MSBuildEvaluationContext to cache `IntrinsicFunctions` from Microsoft.Build.dll

This fixes Issue 75

The existing code for `IntrinsicFunctions` (in `main/src/core/MonoDevelop.Core/MonoDevelop.Projects.MSBuild`) is a local implementation of the functions in Microsoft.Build, but is now very much out-of-date, and many of the functions which are used to evaluate newer project properties are not implemented.

It is referenced preferentially during the property evaluations (rather than the Microsoft.Build.dll referenced in the csproj file), and this causes the property evaluations to fail.  Updating the code so that the Dictionary `cachedIntrinsicFunctions` is created dynamically at runtime from the current `Microsoft.Build.dll` fixes the problem, and all project properties now evaluate correctly.