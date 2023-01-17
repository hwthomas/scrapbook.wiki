Welcome to the scrapbook wiki!

The mono version of msbuild (16.10.1.31701) is run from a script in `/usr/bin` which  
in turn calls `mono /usr/lib/mono/msbuild/15.0/bin/MSBuild.dll`;  


if `dotnet-sdk-5.0` is installed, `dotnet msbuild --version` prints `MSBuild version 16.11.0.36601 for .NET` , and     

if `dotnet-sdk-6.0` is installed, `dotnet msbuild --version` prints `MSBuild version 17.0.0 for .NET`  

Issue #104?

Errors in `vs-editor-api` code when running dotdevelop 

When starting dotdevelop the following startup messages are produced  

    oeDEBUG :: CompositionManager :: INIT-addins-start
    oeDEBUG :: ReadAssembliesFromAddins : from extensionPath /MonoDevelop/Ide/TypeService/PlatformMefHostServices
    ...
    oeDEBUG :: ReadAssembliesFromAddins /home/hwt/build/dd-dd/main/build/AddIns/MonoDevelop.Refactoring/MonoDevelop.Refactoring.dll
    oeDEBUG :: CompositionManager :: INIT-addins-completed
    
    INFO [2023-01-16 15:53:25Z]: Creating MEF composition from runtime
    INFO [2023-01-16 15:53:26Z]: Add-in loaded: MonoDevelop.Deployment.Linux
    INFO [2023-01-16 15:53:27Z]: Updating Welcome Page from 'http://software.xamarin.com/Service/News'.

There are then multiple `MEF discovery errors` of the form:-  

    INFO [2023-01-16 15:53:27Z]: MEF discovery error
    Microsoft.VisualStudio.Composition.PartDiscoveryException: Failure while scanning type
      "Microsoft.VisualStudio.Imaging.ActualHighContrastConverter".
      ---> System.TypeLoadException: Parent class failed to load, due to: ...
    --- End of inner exception stack trace ---
    
These `MEF discovery errors` are followed by a similar number of `MEF composition errors` of the form:-

    INFO [2023-01-16 15:53:27Z]: MEF composition error:
    Microsoft.CodeAnalysis.Editor.VisualBasic.ExtractMethod.ExtractMethodCommandHandler.ctor(renameService):
      expected exactly 1 export matching constraints:
      Contract name: Microsoft.CodeAnalysis.Editor.IInlineRenameService
      TypeIdentityName: Microsoft.CodeAnalysis.Editor.IInlineRenameService
    but found 0.    
    
These all originate from file `main/src/core/MonoDevelop.Ide/MonoDevelop.Ide.Composition/CompositionManager.cs`

Note that in `main/external/vs-editor-api/README.md` it states - 
 
    # WARNING! THIS BRANCH IS A STUB
    
    its intended to compile, NOT TO WORK at this time
    
    it contains Microsoft Visual Studio Editor API resolved over Mono.Xwt-Stubs  

