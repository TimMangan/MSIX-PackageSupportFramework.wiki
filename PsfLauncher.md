The PsfLauncher is an executable that is provided in the PSF to act as a wrapper for any containerized application entry-point that needs the PSF.  The most common use of PsfLauncher is to act at the target of Start Menu items.  The PsfLauncher uses configuration from the config.json file to know what to do, which will include what target application to actually launch inside the container.

PsfLauncher is more than just for those typical start menu entry-points.  It is used for:
> * Start Menu entry-points to exes in the package.
> * Start Menu entry-points to exes not in the package but must run in the container for configuration and/or plug-ins.
> * Start Menu entry-points to non exe targets, like scripts and documents and Web URLs.
> * File Type Association entry-points.
> * Protocol Handler entry-points.

## 32 and 64 Bit
PsfLauncher is available in both 32-bit and 64-bit varieties.  The bitness of the application (Microsoft uses the overloaded term '_Architecture_' for this) must match the bitness of the PsfLauncher used.  This bitness rule also applies to all of the dlls (both PsfRuntime dll and Fixup dlls).

## Only one Application entry in the AppXManifest per exe.
One of the limitations of the MSIX AppXManifest file is that you must have an independent Application element in the manifest for each entry-point, and no two Application elements can have the same exe.  To make this work, we often make multiple copies of PsfLauncher in the package and give them different names.  We recommend starting that name with the 'PsfLauncher' string to make debugging easier. Some tools just call them PsfLauncher1.exe, PsfLauncher2.exe, and so on.

## High-level Overview of PsfLauncher.
The following drawing walks through the typical way that a traditional application is started from a Start Menu shortcut, and how it works with Psflauncher:

![PsfLauncher](https://user-images.githubusercontent.com/19534997/161610078-b619a171-92fc-4e74-a6c6-64e0b3bd714a.png)

In the traditional application, the installer creates a shortcut (lnk file) and deposits into one of the start menu folders.  In windows 10, this is detected and an entry in the Windows 10 Start Menu is added (along with other lnk files and entries from UAP/MSIX packages).  This entry points to the target application and it is normally run outside of the container and/or PSF.

The bottom part of the image shows what happens when the app is containerized with the PSF.

The MSIX package will have an applicaiton entry-point that is added to the start menu. This will now point to a copy of the PsfLaunncher application. Then:
1. PsfLauncher automatically loads in PsfRuntime dll, and this dll finds and reads the Application section of the config.json file to find the matching entry for the name of our PsfLauncher file.
1. That configuration will cause the runtime to start the idenfied target application and 
1. inject another copy of PsfRuntime into that new process.
1. The copy of PsfRuntime in the new process will also locate and read the config.json file, but in this case looking for a matching entry from the Process section of that file, and
1. The PsfRutime in that process will inject and configure any additional Fixup dlls defined in that Process configuration.

## Identifying the correct Application in the config.json
The Applications section of the json identifies applications by matching to the Application Id field of an application in the AppXManifest file and not necessarily the actual name of the exe process.  While other third party tooling may use different naming schemes for the creation of the Id field in the AppXManifest file, the Microsoft MSIX Packaging Tool uses a munging of the process name that you can see in this partial AppXManifest file:

```xml
<Package ...>
   ...
   <Applications>
    <Application Id="PSFLAUNCHEROne" Executable="PsfLauncher1.exe" EntryPoint="Windows.FullTrustApplication">
      <uap:VisualElements BackgroundColor="transparent" DisplayName="7-Zip File Manager" Square150x150Logo="Assets\SevenZFM-Square150x150Logo.png" Square44x44Logo="Assets\SevenZFM-Square44x44Logo.png" Description="7-Zip File Manager">
        <uap:DefaultTile Wide310x150Logo="Assets\SevenZFM-Wide310x150Logo.png" Square310x310Logo="Assets\SevenZFM-Square310x310Logo.png" Square71x71Logo="Assets\SevenZFM-Square71x71Logo.png" />
      </uap:VisualElements>
      ...
    </Application>
    <Application Id="PSFLAUNCHERTwo" Executable="PsfLauncher2.exe"  EntryPoint="Windows.FullTrustApplication">
      ...
    </Application
  </Applications>
</Package>
```

The config.json file for this package might have an applications section such as this:
```json
"applications": [
    {
      "id": "PSFLAUNCHEROne",
      "executable": "VFS\\ProgramFilesX64\\7-Zip\\7zFM.exe",
      "arguments": "",
      "workingDirectory": "VFS\\ProgramFilesX64\\7-Zip"
    },
    {
      "id": "PSFLAUNCHERTwo",
      "executable": "VFS\\ProgramFilesX64\\7-Zip\\7-zip.chm",
      "arguments": "",
      "workingDirectory": ""
    }
  ],
```

Although Start Menu items in Windows 10 do not currently support arguments, Microsoft is considering adding them.  Until then, the launcher is the only way to specify command line arguments to the target application, and this is done in the arguments field of the json configuration of our launcher.

Similarly, the Start Menu items in Windows 10 do not support specification of a working directory of the target application and will always start the app with the System32 folder as the working directory. This may be overridden in the workingDirectory field of the json configuration for our launcher. To make this work like the native lnk files, if the workingDirectory item of the json configuration is left blank, the folder that contains the ultimate target file will be used.

## Support for Process launch and Shell launch
Although Windows 10 Start Menu items may not be files, by using PsfLauncher we can use the shell launch method to get an appropriate client side application to open the file.  This is shown in the previous json for PSFLAUNCHERTWO.  When the launcher sees that the executable file is not an exe file, it will look up the default program for that file type on the end-user system.  It will then use a technique to perform a shell launch and force the resulting program to run inside this container, if possible. Some of the shell launch apps might be AppX based, so starting those inside this container won't be possible for those and the app will be externally started for the file instead.  This might not always work, but it is the best we can do.

When the target executable file in the config.json configuration for the application is not an exe, you must add one of two special powershell script files that act as a secondary helper launcher for the associated command that will be shell launched using the most appropriate FTA for that file type.

| File Types | Required supporting script |
| --- | ----- |
| exe | None |
| cmd or bat | StartMenuCmdWrapper.ps1 |
| all other non exe files | StartMenuShellLaunchWrapper.ps1 |

These scripts should be placed wherever the PsfLauncher is placed, typically in the root folder of the package.  They will ensure that the resulting process will run inside the container and will be eligible for PSF intervention (dependent on the process section of the file).  Keep in mind that if the other applications in your package are 32 bit and the package is run on an x64 system, the fta related process might be 64 bit (will always be 64 bit for the cmd/bat file types), thus the 64-bit version of PsfRuntime and any fixup dlls would be needed as well.

## About PsfLauncher and Processes needing elevation
When the target application contains an internal or external manifest file requesting elevation (such as RequireAdministrator or HighestAvailable), the PSFLauncher must be elevated first.  The PsfLauncher does not include an internal manifest, but you may add an external manifest file in the package to request that elevation. See the "**About PsfLauncher and Processes needing elevation**" section of [PsfLauncher Developer Documentation](https://github.com/TimMangan/MSIX-PackageSupportFramework/tree/develop/PsfLauncher#readme) for more information.

Although often not required, you are supposed to mark the MSIX package with the runElevated capabilities setting in the AppXManifest.

## Configuring PsfLauncher to start a Monitor
A 'monitor' is a program to be started by the launcher before the target program is started.  The most common use of this launcher feature is to start PsfMonitor because the target process will be using PsfTraceFixup.  But this monitor program may be any secondary program that you need to start.  The launcher starts this program and waits a few seconds for it to initialize before starting the target app.

Here is an example of the PsfLauncher configuration for that use:

```json
"applications": [
  {
      "id": "PSFLAUNCHERSixFour",
      "executable": "PrimaryApp.exe",
      "arguments": "/AddedArg"
      "workingDirectory": "",
      "monitor": {
          "executable": "PsfMonitor.exe",
          "arguments": "",
          "asadmin": true,
      }
  }
],
```
## Scripting
The PsfLauncher also supports the configuration of scripts that may be run in conjunction of the target application.  There are two triggers that are available to run a script, and up to one script may be run at each trigger.  These events are:

> * StartScript - runs prior to starting the target application.
> * EndScript - runs after the target application exits.

The script to be run must be a PowerShell PS1 file, and it will be run by a PSF provided wrapper PowerShell script so that the requested PS1 script will be run inside the container.

If a start script is requested, it will begin before the target application.  The script configuration may request that the application start immediately ( "wait"=false ) or it can wait for the script to complete ( "wait"=true ).  If a wait is requested, a maximum wait time field, in milliseconds may be given.  Note that setting the wait with a timeout of 0 means to wait for 0 milliseconds, not wait forever. If a wait is requested, there is an additional rollback field set to true means that the target application will not be started unless the script returns with a exit code of 0. There is no list for alternative exit codes.

If an end script it requested, it will begin after the target application exits.  No wait is possible on this script and an error code for rollback is not supported.

Both scripts may also have arguments, and an option to show or hide the script window is also provided.  While the json syntax also supports a field to specify if the script should run inside or outside the container, this field is currently ignored, and all scripts will run inside the container.

Here is an example of an application configuration that uses scripts.

```json
"applications": [
    {
      "id": "PSFLAUNCHEROne",
      "executable": "Sample.exe",
      "workingDirectory": "",
      "stopOnScriptError": false,
      "scriptExecutionMode": "-ExecutionPolicy Bypass",
	  "startScript":
	  {
		"waitForScriptToFinish": true,
		"timeout": 30000,
		"runOnce": true,
		"showWindow": false,
		"scriptPath": "PackageStartScript.ps1",
		"waitForScriptToFinish": true
		"scriptArguments": "%MsixWritablePackageRoot%\\VFS\\LocalAppData\\Vendor",
	  },
	  "endScript":
	  {
		"scriptPath": "\\server\\scriptshare\\RunMeAfter.ps1",
		"scriptArguments": "ThisIsMe.txt"
	  }
    }
  ],
```

## Special Variables available in the PsfLauncher configuration
It is sometimes necessary to specify file paths in the various fields of the application record that configures PsfLauncher.  This can include the arguments field for the target application, argument field for the monitor, or argument field of scripts.

The two special variables are:
> * %MsixPackageRoot% - which resolves to the location of the package root (typically "C:\Program Files\WindowsApps\PackageFamilyName").
> * %MsixWritablePackageRoot% - which resolves to the location that the FileRedirectionFramework will redirect for copy-on-access and copy-on-write (typically "%LocalAppData%\packages\PackageFamilyName\LocalCache\Microsoft\WritablePackageRoot").

## Controlling process injections
It is the PsfRuntime component that intercepts the CreateProcess functions to control the start of new processes and (in most cases) inject the PsfRuntime into child processes that need it.  But there are cases where this shouldn't be done:

* PsfRuntime is automatically loaded anytime a PsfLauncher is run, so we don't never need to perform an injection into one of those processes.
* Child processes that are scheduled to run outside of the container can't work with the PSF to we don't want the launcher injected into those.
* Certain console exe processes seem to be incompatible with the PSF as well. We don't (yet) know why.  

After PsfRuntime is injected and the new child process starts, this injected runtime uses the Processes section of the `config.json` file to determine if any fixups are required, and if so it loads them up.

Although the original intent of the PSF was to be very prescriptive and specifically list everything that is proved to be required but nothing more, this approach proved to difficult and the more common approach is to define the json with a process configuration for the package using the RegEx wildcard string for the executable field which contains what we generally want to happen, and also add specific process names where we list different options needed.  As the processes are matched serially, this means that the wildcard process match must be the last one in the list.

Below is an example of the a typical configuration whereby any child process except for the ones listed have the FRF.  The three named processes are being excluded for the reasons stated in the bullets above.  The CreateProcess intercept will not inject a PsfRuntime into the new child process if no fixups are listed for the process.

```json
 {
     "applications" [
         ...
     ],
 
    "processes": [
        {
          "executable": "^PsfLauncher.*"
        },
        {
          "executable": "^[Pp]ower[Ss]hell.*"
        },
        {
          "executable": "^notme.exe$"
        },
        {
            "executable": ".*",
            "fixups": [
                {
                    "dll": "FileRedirectionFixup.dll",
                    config {
                        ...
                    }
                }
            ]
        }
    ]
}
```


## More Information
More Information on PsfLauncher may be found in the [PsfLauncher Developer Documentation](https://github.com/TimMangan/MSIX-PackageSupportFramework/tree/develop/PsfLauncher#readme) page.