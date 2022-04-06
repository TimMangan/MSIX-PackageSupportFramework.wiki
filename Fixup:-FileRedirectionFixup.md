The FileRedirectionFixup (FRF for short) is a workhorse fixup library that intercepts a wide variety of Windows API calls that involve the Windows file system and may need help under MSIX.

The general causes of issues resulting in needing the FRF include:
> * Files that are part of the package under either the '_VFS\AppData_' or '_VFS\LocalAppData_' folders are not seen by the application.  On Windows 10 versions prior to 2004 (20H1) this would also happen to package files under '_VFS\AppDataCommon_'.  This issue usually occurs when the application attempts to use the normal path that the application would use when natively installed.  Unlike other VFS folders in the package, these folders are not correctly layered and the application will not see the files in the package without FRF assistance.
> * Files in other VFS folders of the package that the application needs to open for modify. The FRF can assist with this.
> * Files in non VFS folders of the package that the application needs to open for modify.  In addition to solving this issue by using the FRF, Microsoft introduced a new AppXManifest option to solve this also.
> * Accesses that may work improperly due to other redirection.  The FRF will apply Reverse VFS and Reverse Redirection logic when necessary.

When the FRF is used, as files are accessed by the application, an evaluation will be made as to if there is a source for the file inside the package and cause a Copy-on-Access to be made into the MsixWritablePackageRoot folder of the user's LocalAppData folder for this package (if there isn't one already present).  It will then complete the call by using redirection to this copy instead.

The FRF intercepts calls to Open and Find folders and files, however, it does not need to intercept the read/write/close associated with that file access and the intercepted call returns a handle to the application which is then used for those operations, ensuring that the activity will also affect the redirected file without additional interceptions.

The FRF currently targets the following Windows API Calls:
> * CopyFile
> * CopyFileEx
> * CopyFIle2
> * CreateDirectory
> * CreateDirectoryEx
> * CreateHardLink
> * CreateSymbolicLink
> * DeleteFile
> * FindClose
> * FindFirstFile
> * FindFirstFileEx
> * FindNextFile
> * GetFileAttributes
> * GetFileAttributesEx
> * GetPrivateProfileInt
> * GetPrivateProfileSection
> * GetPrivateProfileSectionNames
> * GetPrivateProfileString
> * GetPrivateProfileStruct
> * MoveFile
> * MoveFileEx
> * RemoveDirectory
> * ReplaceFile
> * SearchPath
> * SetFileAttributes
> * GetCurrentDirectory
> * SetCurrentDirectory
> * WritePrivateProfileString
> * WritePrivateProfileStruct

When Microsoft originally wrote the FRF, they assumed that an application might have just a single file or two that needs the fixup.  Therefore, they created an overly complicated configuration that allows you to target just that one or two things.  Our experience with running older applications in MSIX is that they tend to have a lot of different file issues and attempting to identify and target precision configurations is overly tedious as it is a serial process to find each and every process.

So in most cases we instead just configure the FRF to cover all of the general cases that we tend to run into without trying to identify them all individually.  Such a blanket remediation technique has a historical precedent in Microsoft App-V where it worked well.  While this blanket general configuration will look complicated in the following example, it is fortunately boilerplate text that may be used in just about any application that uses the FRF.

```json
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
```
A summary of the processes section of the above example is:
> * A process entry for any PsfLauncher process such that it effectly exempts those processes for fixup dlls.
> * A process entry for any other process running in the container that has the FRF configured for injection.
> * The FRF confiration has a field called `redirectedPaths` that has three sub-fields that contain arrays of specific configuration.  These subfields take effect in calls depending on how the application specified a requested file path:
    > * `packageRelative` is for calls using relative pathing from the package root folder or a working directory folder.
    > * `packageDriveRelative` is for calls using non-package paths from the drive letter (C:\) that the package volume is on.  This type is rarely used and is currently covered as an unrequested default case after `knownFolders` matching has been exhausted.
    > * `knownFolders` is for calls made using paths of known locations (often documented in developer docs as KnownFolderIDs).  These known folders are identified often with the names used in VFS folders, however additional GUIDs are also referenced instead of by name.
> * The `packageRelative` entry includes an exclusion entry for typical file types that we want to exempt from copy-on-access.  These are generally binary components that should not be modified ever.
> * The `knownFolders` entry includes exclusion entries for folder locations we typically do not want to redirect, such as the Desktop folder.

## More Information
More information on the FileRedirectionFixup may be found in the [FileRedirectionFixup Developer Documentation](https://github.com/TimMangan/MSIX-PackageSupportFramework/tree/develop/fixups/FileRedirectionFixup#readme) page.