The RegLegacyFixup provides support for applications that use the registry in ways that would work when run outside of the container but are blocked when running inside of MSIX.

It allows you to define a set of rules that will be used when certain registry calls are intercepted.  Currently the fixup supports two kind of rules:
1. A rule to modify the access permissions that the application is requesting.
1. A rule to ask the fixup to fake the result of a request to delete an item or key.

The RegLegacyFixup will intercept the following Windows API calls to the registry based on the rule type.
These calls are the intercepted functions for the first rule type:
> * RegCreateKeyEx
> * RegOpenKeyEx
> * RegOpenKeyTransacted

While these calls are the intercepted functions for the second rule type:
> * RegDeleteKey
> * RegDeleteKeyEx
> * RegDeleteKeyTransacted
> * RegDeleteValue

Traditional applications were allowed full control over registry keys and items located in the HKCU hive.  This includes not only read and write permissions, but deletion, change of ownership, and other advanced and special permissions.  Under MSIX, the HKLM hive only supports calls requesting Read accesses.  Originally, this also applied to the HKCU, however the MSIX runtime was updated in the Windows 10 2004 (20H1) release to allow support for requests for Read and Write.  Any calls to the registry keys/items defined in the container registry requiring other access permissions will result in an Access Denied error return.

The typical use of the first rule, is to modify the call accesses requested by the application to use an access request type newly defined in the OS called MAX_ALLOWED.  When requested with this new access type, the key will be opened with whatever permissions that the MSIX runtime supports at that time.  Assuming that the application did not actually require the additional permissions, the application will work as intended.  Especially for older applications, it is not that unusual for the application to open registry keys under HKCU for the FULL_CONTROL access type and assume that the call will always succeed.  Under MSIX without this fix the application may crash or request re-installation.

The typical use of the second rule is when the traditional application used the registry as a scratch space and wants to clean up after itself when shutting down.  As deletion of registry keys/values that are part of the package container registry hive are not permitted, this may also cause the application to crash or produce errors.  In faking this deletion, it is possible that the application may have issues when next run, but our experience so far indicates that this has not been an issue so far.

The configuration for this fixup consists of an field called `remediation`, which is an array of rules.  Each of these rules consists of four name/value pairs:
> * `type`, which defines the rule type with a value of `ModifyKeyAccess` or `FakeDelete`.
> * `hive`, which defines the hive with values `HKCU` or `HKLM`.
> * `patterns`, which is an array of RegEx strings to speficy the path (not including hive) to be affected.
> * `access`, which is a name that specifies a combination of requested access type and substituted access type. This is only used for the `ModifyKeyAccess` type.

The most common use of this fixup is to define three rules that cover most situations facing applications.  This is shown in the example below:

```json
    {
      "dll": "RegLegacyFixups.dll",
      "config": [
        {
          "remediation": [
            {
              "type": "ModifyKeyAccess",
              "hive": "HKCU",
              "patterns": [
                ".*"
              ],
              "access": "Full2MaxAllowed"
            },
            {
              "type": "ModifyKeyAccess",
              "hive": "HKCU",
              "patterns": [
                ".*"
              ],
              "access": "RW2MaxAllowed"
            },
            {
              "type": "FakeDelete",
              "hive": "HKCU",
              "patterns": [
                ".*"
              ]
            }
          ]
        }
      ]
    }
```

#More Information
More information on the RegLegacyFixup may be found on the [Developer Documentation](https://github.com/TimMangan/MSIX-PackageSupportFramework/tree/develop/fixups/RegLegacyFixups#readme) page.
