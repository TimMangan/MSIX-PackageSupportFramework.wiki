<html>
<body>
<!--StartFragment--><p style="box-sizing: border-box; margin-top: 0px !important; margin-bottom: 16px; color: rgb(36, 41, 47); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The MfrFixup (MFR for short) is the replacement for the FileRedirectionFixup (FRF) library, written to encapsulate all of the knowledge gained in building the FRF over the last several years into a more functional and capable replacement.  Like the FRF, the MFR intercepts a wide variety of Windows API calls that involve the Windows file system and may need help under MSIX.</p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 47); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The general causes of issues resulting in needing the FRF include:</p><blockquote style="box-sizing: border-box; margin: 0px 0px 16px; padding: 0px 1em; color: var(--color-fg-muted); border-left: 0.25em solid var(--color-border-default); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><ul style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 0px;"><li style="box-sizing: border-box;">Files that are part of the package under either the '<em style="box-sizing: border-box;">VFS\AppData</em>' or '<em style="box-sizing: border-box;">VFS\LocalAppData</em>' folders are not seen by the application. On Windows 10 versions prior to 2004 (20H1) this would also happen to package files under '<em style="box-sizing: border-box;">VFS\AppDataCommon</em>'. This issue usually occurs when the application attempts to use the normal path that the application would use when natively installed. Unlike other VFS folders in the package, these folders are not correctly layered and the application will not see the files in the package without FRF assistance.</li><li style="box-sizing: border-box; margin-top: 0.25em;">Files in other VFS folders of the package that the application needs to open for modify. The FRF can assist with this.</li><li style="box-sizing: border-box; margin-top: 0.25em;">Files in non VFS folders of the package that the application needs to open for modify. In addition to solving this issue by using the FRF, Microsoft introduced a new AppXManifest option to solve this also.</li><li style="box-sizing: border-box; margin-top: 0.25em;">Accesses that may work improperly due to other redirection. The FRF will apply Reverse VFS and Reverse Redirection logic when necessary.</li></ul></blockquote><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 47); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">When the FRF is used, as files are accessed by the application, an evaluation will be made as to if there is a source for the file inside the package and cause a Copy-on-Access to be made into the MsixWritablePackageRoot folder of the user's LocalAppData folder for this package (if there isn't one already present). It will then complete the call by using redirection to this copy instead.</p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 47); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The FRF intercepts calls to Open and Find folders and files, however, it does not need to intercept the read/write/close associated with that file access and the intercepted call returns a handle to the application which is then used for those operations, ensuring that the activity will also affect the redirected file without additional interceptions.</p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 47); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The FRF currently targets the following Windows API Calls:</p>

API | API | API | API | API
-- | -- | -- | -- | --
CopyFile | CopyFileEx | CopyFile2 | CreateDirectory | CreateDirectoryEx
CreateFile | CreateFile2 | CreateHardLink | CreateSymbolicLink | DeleteFile
GetFileAttributes | GetFileAttributesEx | FindNextFile | FindFirstFileEx | FindNextFile
FindClose | GetPrivateProfileInt | GetPrivateProfileSection | GetPrivateProfileSectionNames | GetPrivateProfileString
GetPrivateProfileStruct | MoveFile | MoveFileEx | ReadDirectoryChangesW | RemoveDirectory
ReplaceFile | SearchPath | SetFileAttributes | GetCurrentDirectory | SetCurrentDirectory
WritePrivateProfileString | WritePrivateProfileStruct |   |   |  

<h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: var(--base-text-weight-semibold, 600); line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--color-border-muted); color: rgb(36, 41, 47); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><a id="user-content-more-information" class="anchor" aria-hidden="true" href="https://github.com/TimMangan/MSIX-PackageSupportFramework/wiki/Fixup:-FileRedirectionFixup#more-information" style="box-sizing: border-box; background-color: transparent; color: var(--color-accent-fg); text-decoration: none; float: left; padding-right: 4px; margin-left: -20px; line-height: 1;"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a></h2><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>The FileRedirectionFixup (FRF for short) is a workhorse fixup library that intercepts a wide variety of Windows API calls that involve the Windows file system and may need help under MSIX.

The general causes of issues resulting in needing the FRF include:

Files that are part of the package under either the 'VFS\AppData' or 'VFS\LocalAppData' folders are not seen by the application. On Windows 10 versions prior to 2004 (20H1) this would also happen to package files under 'VFS\AppDataCommon'. This issue usually occurs when the application attempts to use the normal path that the application would use when natively installed. Unlike other VFS folders in the package, these folders are not correctly layered and the application will not see the files in the package without FRF assistance.
Files in other VFS folders of the package that the application needs to open for modify. The FRF can assist with this.
Files in non VFS folders of the package that the application needs to open for modify. In addition to solving this issue by using the FRF, Microsoft introduced a new AppXManifest option to solve this also.
Accesses that may work improperly due to other redirection. The FRF will apply Reverse VFS and Reverse Redirection logic when necessary.
When the FRF is used, as files are accessed by the application, an evaluation will be made as to if there is a source for the file inside the package and cause a Copy-on-Access to be made into the MsixWritablePackageRoot folder of the user's LocalAppData folder for this package (if there isn't one already present). It will then complete the call by using redirection to this copy instead.

The FRF intercepts calls to Open and Find folders and files, however, it does not need to intercept the read/write/close associated with that file access and the intercepted call returns a handle to the application which is then used for those operations, ensuring that the activity will also affect the redirected file without additional interceptions.

The FRF currently targets the following Windows API Calls:

API	API	API	API	API
CopyFile	CopyFileEx	CopyFile2	CreateDirectory	CreateDirectoryEx
CreateFile	CreateFile2	CreateHardLink	CreateSymbolicLink	DeleteFile
GetFileAttributes	GetFileAttributesEx	FindNextFile	FindFirstFileEx	FindNextFile
FindClose	GetPrivateProfileInt	GetPrivateProfileSection	GetPrivateProfileSectionNames	GetPrivateProfileString
GetPrivateProfileStruct	MoveFile	MoveFileEx	ReadDirectoryChangesW	RemoveDirectory
ReplaceFile	SearchPath	SetFileAttributes	GetCurrentDirectory	SetCurrentDirectory
WritePrivateProfileString	WritePrivateProfileStruct			
Note 1: ReadDirectoryChangesW and ReadDirectoryChangesEx are intercepts that log details only at this time. Applications call these functions with a handle to a directory to monitor changes made under that directory. In most cases, the app would have received a handle to the redirected directory, which is the folder where any changes would be made. There is concern that it is possible for the app to receive a handle from the package, so this logging, which occurs in a minimal form in the release build, will alert you that this function is being used. Testing using the debug build will display the file path associated with this handle. If a handle to a wrong path is discovered, additional work to the fixup may be warranted (Please log an issue to this GitHub repository if you find one).

Note 2: Applications may use posix interfaces to the file system. Each of the functions we have analyzed so far seem to call APIs supported by the FRF. Thus at this time these functions are not being intercepted, If you find an app needing additional support due to posix interfaces, please add an issue to this GitHub repository. The Posix functions under consideration are in ucrtbase.dll, with interfaces such as OpenFile.

When Microsoft originally wrote the FRF, they assumed that an application might have just a single file or two that needs the fixup. Therefore, they created an overly complicated configuration that allows you to target just that one or two things. Our experience with running older applications in MSIX is that they tend to have a lot of different file issues and attempting to identify and target precision configurations is overly tedious as it is a serial process to find each and every process.

So in most cases we instead just configure the FRF to cover all of the general cases that we tend to run into without trying to identify them all individually. Such a blanket remediation technique has a historical precedent in Microsoft App-V where it worked well. While this blanket general configuration will look complicated in the following example, it is fortunately boilerplate text that may be used in just about any application that uses the FRF.

  "processes": [
    {
      "executable": "^PsfLauncher.*",
      "fixups": []
    },
    {
      "executable": ".*",
      "fixups": [
        {
          "dll": "VFS\\ProgramFilesX64\\FileZilla FTP Client\\FileRedirectionFixup.dll",
          "config": {
            "redirectedPaths": {
              "packageRelative": [
                {
                  "base": "",
                  "patterns": [
                    ".*\\.[eE][xX][eE]$",
                    ".*\\.[dD][lL][lL]$",
                    ".*\\.[tT][lL][bB]$",
                    ".*\\.[oO][cC][xX]$",
                    ".*\\.[cC][oO][mM]$",
                    ".*\\.[fF][oO][nN]$",
                    ".*\\.[tT][tT][cC]$",
                    ".*\\.[tT][tT][fF]$",
                    ".*\\.[zZ][iI][pP].*"
                  ],
                  "isExclusion": true
                },
                {
                  "base": "",
                  "patterns": [
                    ".*"
                  ]
                }
              ],
              "packageDriveRelative": [],
              "knownFolders": [
                {
                  "id": "FDD39AD0-238F-46AF-ADB4-6C85480369C7",
                  "relativePaths": [
                    {
                      "base": "",
                      "patterns": [
                        ".*"
                      ],
                      "isExclusion": "true"
                    }
                  ]
                },
                {
                  "id": "LocalAppData",
                  "relativePaths": [
                    {
                      "base": "",
                      "patterns": [
                        ".*"
                      ]
                    }
                  ]
                },
                {
                  "id": "RoamingAppData",
                  "relativePaths": [
                    {
                      "base": "",
                      "patterns": [
                        ".*"
                      ]
                    }
                  ]
                },
                {
                  "id": "ProgramFilesX86",
                  "relativePaths": [
                    {
                      "base": "",
                      "patterns": [
                        ".*"
                      ]
                    }
                  ]
                },
                {
                  "id": "ProgramFilesCommonX86",
                  "relativePaths": [
                    {
                      "base": "",
                      "patterns": [
                        ".*"
                      ]
                    }
                  ]
                },
                {
                  "id": "ProgramFilesX64",
                  "relativePaths": [
                    {
                      "base": "",
                      "patterns": [
                        ".*"
                      ]
                    }
                  ]
                },
                {
                  "id": "ProgramFilesCommonX64",
                  "relativePaths": [
                    {
                      "base": "",
                      "patterns": [
                        ".*"
                      ]
                    }
                  ]
                },
                {
                  "id": "SystemX86",
                  "relativePaths": [
                    {
                      "base": "",
                      "patterns": [
                        ".*"
                      ]
                    }
                  ]
                },
                {
                  "id": "System",
                  "relativePaths": [
                    {
                      "base": "",
                      "patterns": [
                        ".*"
                      ]
                    }
                  ]
                },
                {
                  "id": "Windows",
                  "relativePaths": [
                    {
                      "base": "",
                      "patterns": [
                        ".*"
                      ]
                    }
                  ]
                },
                {
                  "id": "ProgramData",
                  "relativePaths": [
                    {
                      "base": "",
                      "patterns": [
                        ".*"
                      ]
                    }
                  ]
                }
              ]
            }
          }
        }
      ]
    }
  ]
A summary of the processes section of the above example is:

A process entry for any PsfLauncher process such that it effectly exempts those processes for fixup dlls.
A process entry for any other process running in the container that has the FRF configured for injection.
The FRF confiration has a field called redirectedPaths that has three sub-fields that contain arrays of specific configuration. These subfields take effect in calls depending on how the application specified a requested file path and will be processed in this order (no matter which order they appear in the file): > * packageRelative is for calls using relative pathing from the package root folder or a working directory folder. > * packageDriveRelative is for calls using non-package paths from the drive letter (C:) that the package volume is on. This type is rarely used and is currently covered as an unrequested default case after knownFolders matching has been exhausted. > * knownFolders is for calls made using paths of known locations (often documented in developer docs as KnownFolderIDs). These known folders are identified often with the names used in VFS folders, however additional GUIDs are also referenced instead of by name.
The packageRelative entry includes an exclusion entry for typical file types that we want to exempt from copy-on-access. These are generally binary components that should not be modified ever. Sometimes we can enter exclusions for folders too.
The knownFolders entry includes exclusion entries for folder locations we typically do not want to redirect, such as the Desktop folder or (as in the example above) the user's Documents folder. This entry might be needed if, for example, the package includes a document file that should be seen by the app but any additional files written should go to the real documents folder and not redirected to the WritablePackageRoot.
Known Folders and VFS Paths
The MSIX, and/or the FRF use the following known list of VFS Path Names and KnownFolderIDs. VFS Path Names are used for packageRelative entries and FolderId/extraGuids are used for knownFolder entries:

Known VFS names in MSIX	FolderId\extraGuids	Typical path on x64 System
AppVSystem32Catroot2	FOLDERID_System\catroot2	C:\Windows\System32\catroot2
AppVSystem32Catroot	FOLDERID_System\catroot	C:\Windows\SysWOW64\catroot
AppVSystem32DriversEtc	FOLDERID_System\drivers\etc	C:\Windows\System32\Drivers\etc
AppVSystemreDriverstore	FOLDERID_System\driverstore	C:\Windows\System32\DriverStore
AppVSystem32Logfiles	FOLDERID_System\logfiles	C:\Windows\System32\LogFiles
AppVSystem32Spool	FOLDERID_System\spool	C:\Windows\System32\Spool
SystemX86	FOLDERID_SystemX86	C:\Windows\SysWOW64
ProgramFilesCommonX86	FOLDERID_ProgramFilesCommonX86	C:\Program Files (x86)\Common Files
ProgramFilesX86	FOLDERID_ProgramFilesX86	C:\Program Files (x86)
SystemX64	FOLDERID_System	C:\Windows\System32
ProgramFilesCommonX64	FOLDERID_ProgramFilesX64	C:\Program Files\Common Files
System	FOLDERID_System	C:\Windows\System32
Fonts	FOLDERID_Fonts	C:\Windows\Fonts
Windows	FOLDERID_Windows	C:\Windows
Common AppData	FOLDERID_ProgramData	C:\ProgramData
Local AppData	FOLDERID_LocalAppData	C:\Users\UserName\AppData\Local
AppData	FOLDERID_RoamingAppData	C:\Users\UserName\AppData\Roaming
Common Desktop	FOLDERID_PublicDesktop	C:\ProgramData\Desktop
Common Programs	FOLDERID_CommonPrograms	C:\ProgramData\Microsoft\Windows\Start Menu\Programs
LOCALAPPDATALOW	FOLDERID_LocalAppDataLow	C:\Users\UserName\AppData\LocalLow
B4BFCC3A-DB2C-424C-B029-7FE99A87C641	C:\Users\UserName\Desktop
FDD39AD0-238F-46AF-ADB4-6C85480369C7	C:\Users\UserName\Documents
56784854-C6CB-462B-8169-88E350ACB882	C:\Users\UserName\Contacts
374DE290-123F-4565-9164-39C4925E467B	C:\Users\UserName\Downloads
1777F761-68AD-4D8A-87BD-30B759FA33DD	C:\Users\UserName\Favorites
4BD8D571-6D19-48D3-BE97-422220080E43	C:\Users\UserName\Music
31C0DD25-9439-4F12-BF41-7FF4EDA38722	C:\Users\UserName\3D Objects
33E28130-4E1E-4676-835A-98395C3BC3BB	C:\Users\UserName\Pictures
AE50C081-EBD2-438A-8655-8A092E34987A	C:\Users\UserName\Recent
A63293E8-664E-48DB-A079-DF759E0509F7	C:\Users\UserName\Templates
18989B1D-99B5-455B-841C-AB7C74E4DDFC	C:\Users\UserName\Videos
[Other GUIDs](https://docs.microsoft.com/en-us/dotnet/desktop/winforms/controls/known-folder-guids-for-file-dialog-custom-places?view=netframeworkdesktop-4.8)	Other...
AppVPackageDrive		C:\