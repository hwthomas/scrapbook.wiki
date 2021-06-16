Welcome to the scrapbook wiki! \  
@lytico  After upgrading linuxmint, the current version of msbuild is 16.9.0.  Apart from that, mono and dotnet versions are as yours.  Building dotdevelop with msbuild 16.9.0 then results in 2 errors as follows \  
  
"/home/hwt/build/dotdevelop/main/Main.sln" (default target) (1) -> \  
"/home/hwt/build/dotdevelop/main/src/addins/MonoDevelop.GtkCore/MonoDevelop.GtkCore.csproj" (default target) (69) -> \  
"/home/hwt/build/dotdevelop/main/src/addins/MonoDevelop.Refactoring/MonoDevelop.Refactoring.csproj" (default target) (72:2) -> \  
"/home/hwt/build/dotdevelop/main/src/addins/MonoDevelop.TextEditor/MonoDevelop.TextEditor/MonoDevelop.TextEditor.csproj" (default target) (75:2) -> \  
(CoreCompile target) -> 
  /home/hwt/build/dotdevelop/main/src/addins/MonoDevelop.TextEditor/MonoDevelop.TextEditor/obj/Debug/net472/MonoDevelop.TextEditor.AssemblyInfo.cs(21,12): error CS1726: Friend assembly reference 'MonoDevelop.TextEditor.Cocoa' is invalid. Strong-name signed assemblies must specify a public key in their InternalsVisibleTo declarations. [/home/hwt/build/dotdevelop/main/src/addins/MonoDevelop.TextEditor/MonoDevelop.TextEditor/MonoDevelop.TextEditor.csproj] \  
  /home/hwt/build/dotdevelop/main/src/addins/MonoDevelop.TextEditor/MonoDevelop.TextEditor/obj/Debug/net472/MonoDevelop.TextEditor.AssemblyInfo.cs(22,12): error CS1726: Friend assembly reference 'MonoDevelop.TextEditor.Wpf' is invalid. Strong-name signed assemblies must specify a public key in their InternalsVisibleTo declarations. [/home/hwt/build/dotdevelop/main/src/addins/MonoDevelop.TextEditor/MonoDevelop.TextEditor/MonoDevelop.TextEditor.csproj] \  
    131 Warning(s) \  
    2 Error(s) \  
  
It would be good if this could be fixed, so that the wiki pages can be updated to work with the latest debian/ubuntu repos


