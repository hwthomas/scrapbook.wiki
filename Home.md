Welcome to the scrapbook wiki! \  
@lytico  
After upgrading linuxmint, the current version of msbuild is 16.9.0.  Apart from that, mono and dotnet versions are as yours.  Building dotdevelop with msbuild 16.9.0 then results in 2 errors as follows \  
  
"/home/hwt/build/dotdevelop/main/Main.sln" (default target) (1) -> \  
"/home/hwt/build/dotdevelop/main/src/addins/MonoDevelop.GtkCore/MonoDevelop.GtkCore.csproj" (default target) (69) -> \  
"/home/hwt/build/dotdevelop/main/src/addins/MonoDevelop.Refactoring/MonoDevelop.Refactoring.csproj" (default target) (72:2) -> \  
"/home/hwt/build/dotdevelop/main/src/addins/MonoDevelop.TextEditor/MonoDevelop.TextEditor/MonoDevelop.TextEditor.csproj" (default target) (75:2) -> \  
(CoreCompile target) -> 
  /home/hwt/build/dotdevelop/main/src/addins/MonoDevelop.TextEditor/MonoDevelop.TextEditor/obj/Debug/net472/MonoDevelop.TextEditor.AssemblyInfo.cs(21,12): error CS1726: Friend assembly reference 'MonoDevelop.TextEditor.Cocoa' is invalid. Strong-name signed assemblies must specify a public key in their InternalsVisibleTo declarations. [/home/hwt/build/dotdevelop/main/src/addins/MonoDevelop.TextEditor/MonoDevelop.TextEditor/MonoDevelop.TextEditor.csproj] \  
  /home/hwt/build/dotdevelop/main/src/addins/MonoDevelop.TextEditor/MonoDevelop.TextEditor/obj/Debug/net472/MonoDevelop.TextEditor.AssemblyInfo.cs(22,12): error CS1726: Friend assembly reference 'MonoDevelop.TextEditor.Wpf' is invalid. Strong-name signed assemblies must specify a public key in their InternalsVisibleTo declarations. [/home/hwt/build/dotdevelop/main/src/addins/MonoDevelop.TextEditor/MonoDevelop.TextEditor/MonoDevelop.TextEditor.csproj] \  
    131 Warning(s) \  
    2 Error(s) \  
  
It would be good if this could be fixed, then the wiki Build pages can be updated to work with the current debian/ubuntu repos    
  
On latest **Archlinux**, mono msbuild and dotnet are the same as for debian/ubuntu, apart from dotnet sdk being 3.1.410 instead of 3.1.401.  Building dotnet with msbuild 16.9.0 then fails with 1 error as follows \  
  
"/home/hwt/build/dotdevelop/main/Main.sln" (default target) (1) -> \  
"/home/hwt/build/dotdevelop/main/src/core/MonoDevelop.Core/MonoDevelop.Core.csproj.metaproj" (default target) (2) -> \  
"/home/hwt/build/dotdevelop/main/msbuild/MDBuildTasks/MDBuildTasks.csproj" (default target) (3) -> \  
(ResolveAssemblyReferences target) -> \  
  /usr/lib/mono/msbuild/Current/bin/Microsoft.Common.CurrentVersion.targets(2198,5): error MSB3248: Parameter "AssemblyFiles" has invalid value "/usr/lib/mono/4.7.2-api/mscorlib.dll". Could not load file or assembly 'System.Reflection.Metadata, Version=5.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a' or one of its dependencies. [/home/hwt/build/dotdevelop/main/msbuild/MDBuildTasks/MDBuildTasks.csproj] \  
  1 Warning(s) \  
  1 Error(s) \  
  
It's odd that this differs from the debian/ubuntu build (though it's probably hiding more errors). \  
  
Downgrading msbuild to 16.8.0 fixes the build in all cases above.  Any ideas?


