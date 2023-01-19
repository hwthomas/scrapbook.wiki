Welcome to the scrapbook wiki!

The mono version of msbuild (16.10.1.31701) is run from a script in `/usr/bin` which  
in turn calls `mono /usr/lib/mono/msbuild/15.0/bin/MSBuild.dll`;  


if `dotnet-sdk-5.0` is installed, `dotnet msbuild --version` prints `MSBuild version 16.11.0.36601 for .NET` , and     

if `dotnet-sdk-6.0` is installed, `dotnet msbuild --version` prints `MSBuild version 17.0.0 for .NET`  

Issue #104?

Errors in `vs-editor-api` code when running dotdevelop 

When starting dotdevelop the following startup messages are produced  
 
```
oeDEBUG :: CompositionManager :: INIT-addins-start
oeDEBUG :: ReadAssembliesFromAddins : from extensionPath /MonoDevelop/Ide/TypeService/PlatformMefHostServices
...
oeDEBUG :: ReadAssembliesFromAddins /home/hwt/build/dd-dd/main/build/AddIns/MonoDevelop.Refactoring/MonoDevelop.Refactoring.dll
oeDEBUG :: CompositionManager :: INIT-addins-completed

INFO [2023-01-16 15:53:25Z]: Creating MEF composition from runtime
INFO [2023-01-16 15:53:26Z]: Add-in loaded: MonoDevelop.Deployment.Linux
INFO [2023-01-16 15:53:27Z]: Updating Welcome Page from 'http://software.xamarin.com/Service/News'.
```
There are then multiple `MEF discovery errors` of the form:-  

```
INFO [2023-01-17 16:42:35Z]: MEF discovery error
Microsoft.VisualStudio.Composition.PartDiscoveryException: Failure while scanning type "Microsoft.VisualStudio.Imaging.ActualHighContrastConverter". ---> System.TypeLoadException: Parent class failed to load, due to: Generic Type Definition failed to init, due to: Could not resolve type with token 010000e8 from typeref (expected class 'System.Windows.Data.IMultiValueConverter' in assembly 'PresentationFramework, Version=4.0.0.0, Culture=neutral, PublicKeyToken=31bf3856ad364e35') assembly:PresentationFramework, Version=4.0.0.0, Culture=neutral, PublicKeyToken=31bf3856ad364e35 type:System.Windows.Data.IMultiValueConverter member:(null) assembly:/home/hwt/build/dd-dd/main/build/bin/Microsoft.VisualStudio.Utilities.dll type:MultiValueConverter`3 member:(null) assembly:/home/hwt/build/dd-dd/main/build/bin/Microsoft.VisualStudio.Utilities.dll type:MultiValueConverter`3 member:(null)
  at (wrapper managed-to-native) System.RuntimeType.GetMethodsByName_native(System.RuntimeType,intptr,System.Reflection.BindingFlags,System.RuntimeType/MemberListType)
  at System.RuntimeType.GetMethodsByName (System.String name, System.Reflection.BindingFlags bindingAttr, System.RuntimeType+MemberListType listType, System.RuntimeType reflectedType) [0x0001b] in <282c4228012f4f3d96bdf0f2b2dea837>:0 
  at System.RuntimeType.GetMethodCandidates (System.String name, System.Reflection.BindingFlags bindingAttr, System.Reflection.CallingConventions callConv, System.Type[] types, System.Int32 genericParamCount, System.Boolean allowPrefixLookup) [0x00010] in <282c4228012f4f3d96bdf0f2b2dea837>:0 
  at System.RuntimeType.GetMethods (System.Reflection.BindingFlags bindingAttr) [0x00000] in <282c4228012f4f3d96bdf0f2b2dea837>:0 
  at Microsoft.VisualStudio.Composition.AttributedPartDiscoveryV1.CreatePart (System.Type partType, System.Boolean typeExplicitlyRequested) [0x0005b] in <40e96ef4b67e43a4a43b85e33e486a92>:0 
  at Microsoft.VisualStudio.Composition.PartDiscovery+CombinedPartDiscovery.CreatePart (System.Type partType, System.Boolean typeExplicitlyRequested) [0x00020] in <40e96ef4b67e43a4a43b85e33e486a92>:0 
  at Microsoft.VisualStudio.Composition.PartDiscovery+<>c__DisplayClass29_0.<CreateDiscoveryBlockChain>b__0 (System.Type type) [0x00000] in <40e96ef4b67e43a4a43b85e33e486a92>:0 
   --- End of inner exception stack trace ---

```

These `MEF discovery errors` are followed by a similar number of `MEF composition errors` of the form:-

```
INFO [2023-01-19 17:10:03Z]: MEF composition error: Microsoft.CodeAnalysis.Editor.Implementation.CodeActions.CodeActionEditHandlerService.ctor(renameService): expected exactly 1 export matching constraints:
    Contract name: Microsoft.CodeAnalysis.Editor.IInlineRenameService
    TypeIdentityName: Microsoft.CodeAnalysis.Editor.IInlineRenameService
but found 0.
INFO [2023-01-19 17:10:03Z]: MEF composition error: Microsoft.CodeAnalysis.Editor.Implementation.CodeActions.CodeActionEditHandlerService.ctor(previewService): expected exactly 1 export matching constraints:
    Contract name: Microsoft.CodeAnalysis.Editor.IPreviewFactoryService
    TypeIdentityName: Microsoft.CodeAnalysis.Editor.IPreviewFactoryService
but found 0.
INFO [2023-01-19 17:10:03Z]: MEF composition error: Microsoft.CodeAnalysis.Editor.Implementation.Peek.PeekableItemSourceProvider.ctor(peekResultFactory): expected exactly 1 export matching constraints:
    Contract name: Microsoft.VisualStudio.Language.Intellisense.IPeekResultFactory
    TypeIdentityName: Microsoft.VisualStudio.Language.Intellisense.IPeekResultFactory
but found 0.
```

```
INFO [2023-01-16 15:53:27Z]: MEF composition error:
Microsoft.CodeAnalysis.Editor.VisualBasic.ExtractMethod.ExtractMethodCommandHandler.ctor(renameService):
  expected exactly 1 export matching constraints:
  Contract name: Microsoft.CodeAnalysis.Editor.IInlineRenameService
  TypeIdentityName: Microsoft.CodeAnalysis.Editor.IInlineRenameService
but found 0.    
```    
These all originate from calls from `main/src/core/MonoDevelop.Ide/MonoDevelop.Ide.Composition/CompositionManager.cs`

Note that in `main/external/vs-editor-api/README.md` it states - 
``` 
# WARNING! THIS BRANCH IS A STUB
  its intended to compile, NOT TO WORK at this time
  it contains Microsoft Visual Studio Editor API resolved over Mono.Xwt-Stubs  
```

