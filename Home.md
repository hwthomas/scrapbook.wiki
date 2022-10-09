Welcome to the scrapbook wiki!

The mono version of msbuild (16.10.1.31701) is run from a script in `/usr/bin` which in turn calls `mono /usr/lib/mono/msbuild/15.0/bin/MSBuild.dll`;  
dotnet also includes a later version of msbuild (16.11.0.36601) which can be invoked with `dotnet msbuild` (eg `dotnet msbuild -version`).
Now that .net6.0 is released, `dotnet msbuild -version` prints msbuild version 17.0  

**Issue #89**

New Project Wizard hangs when creating a new `.net5.0` or `.net6.0` project  

**Steps to reproduce**  

From File=>New_Solution page, choose a `.NET Core App` template for the new project, and click `Next`  
Select `.net5.0` or `.net6.0` for the target framework and click `Next`  
Fill in Project and Solution name and click `Create`  

**Result**

New Project Wizard hangs, and an exception is raised :-  

    ERROR [2022-10-05 12:32:37Z]: An unhandled exception has occurred. Terminating MonoDevelop? False
    System.ApplicationException: No template found matching condition 'UseNetCore20=true'.
      at MonoDevelop.Ide.Projects.NewProjectDialogController.GetTemplateForProcessing () [0x0003d] in <dfac33752c73413e9f1a906d0ec277fd>:0  

the `Previous` button is still active, and the Project Wizard can then be cancelled.  
  
The exception is raised because there are currently no templates to match .net5.0 or .net6.0 frameworks

**PR #90**  

Extend SupportedSDK list and add Sdk5.0/6.0 templates  

Guided by commit `d844bc765c`  (https://github.com/dotdevelop/dotdevelop/commit/d844bc765c)) which dealt with extending netcoreapp3.0 to netcoreapp3.1 templates, this PR...

- Extends SupportedSDK lists in ProjectTemplateWizard, TemplateStringTagProvider, etc

- Adds Sdk5.0/6.0 templates to MonoDevelop.DotnetCore.addin.xml and MonoDevelop.ASpNetCore.addin.xml  
  
This allows net5.0 and net6.0 projects to be created, and fixes Issue #89
    
These template updates  were overlooked in the menu limit changes in PR #76 
 
Note that the new projects cannot yet be saved (see ongoing Issue #79)
