The DynamicLibraryFixup allows for specifying dlls that should be loaded from specified locations, typically within the package.

Applications typically use the Windows API '_LoadLibrary_' to load dlls into their process by using the name of the dll without information specifying the path to the dll.  This API will use a variety of techniques to locate a dll with this name, including the working directory of the process, App Paths registration of per-application folders, and the folders contained in the Path variable.  There is also a dynamic folder registration method available to .Net based applications.

This fixup will intercept the '_LoadLibrary_' calls made by the application to first consult for registration of dll paths in the config.json file and loading them using the full path. 

It is possible to specify the configuration of this fixup to address a single dll that is causing a problem, however it is reasonable for tooling that creates packages with the PSF to automatically find and add all dlls in the package into this configuration.

The configuration for this fixup includes a setting, '_forcePackageDllUse_', that is used to determine if these paths should be checked from this configuration path before passing through the original call or after.  The normal use is to set this directive to true.

The configuration for the fixup also has a list of the dlls called '_relativeDllPaths_'.  Each member of that list has a '_name_', '_filepath_', and optional '_architecture_'.

The configuration if further defined on the [developer description for DynamicLibraryFixup](https://github.com/TimMangan/MSIX-PackageSupportFramework/edit/develop/fixups/DynamicLibraryFixup/readme.md) page.

Below is an example of a configuration which might be appropriate for a package that contains both 32 and 64 bit processes including a dll that is provided in 32 and 64 bit instances in different folders.

```json
{
   "dll": "DynamicLibraryFixup.dll",
   "config": {
      "forcePackageDllUse": true,
      "relativeDllPaths": [
         {
            "name": "File1.dll",
            "filepath": "VFS\\ProgramFilesX64\\Vendor\\PrimaryApp\\File1.dll",
            "architecture": "x64"
         },
         {
            "name": "File1.dll",
            "filepath": "VFS\\ProgramFilesX64\\Vendor\\SecondaryApp\\File1.dll"
            "architecture": "x86"
         },
         {
            "name": "File2.dll",
            "filepath": "VFS\\ProgramFilesX64\\Vendor\\Common\\File2.dll"
            "architecture": "AnyCPU"
         },
         {
            "name": "file3.dll",
            "filepath": "VFS\\ProgramFilesX64\\Vendor\\lib\\File2.dll"
         },
         {
            "name": "vcruntime140d.dll",
            "filepath": "VFS\\SystemX64\\vcruntime140d.dll"
         },
         {
            "name": "ucrtbased.dll",
            "filepath": "VFS\\SystemX64\\ucrtbased.dll"
         }
      ]
   }
},
```