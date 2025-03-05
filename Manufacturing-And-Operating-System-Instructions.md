# Manufacturing and Operating System Instructions

## Understanding which releases to use

Today there are two [releases](https://github.com/microsoft/secureboot_objects/releases) as defined in [Secure Boot Objects](https://github.com/microsoft/secureboot_objects/releases).

These are `v<major>-<minor>-<revision>` and `v<major>-<minor>-<revision>-signed`.

### `v<major>-<minor>-<revision>`

The intention of `v<major>-<minor>-<revision>` is that they are used by manufacture's to provide reasonable default templates for secure boot. However it is up to manufacture's which defaults they use.

For more information on the firmware details about how to consume these files see [Firmware Build Process](Firmware-Build-Process.md)

Operating systems can choose to apply these if the system has secure boot disabled. Some platform implementations may prevent this or have additional requirements like the PK needs to be self signed. These should be performed by an Advanced User.

### `v<major>-<minor>-<revision>`-signed

> ⚠️ IMPORTANT

This information is for Advanced Users. If you are unfamiliar with the Secure Boot Process it is highly
recommended that you allow your Operating System to service Secure Boot. These files are meant for
Operating System maintenance needs of operating systems other than Windows (e.g. Linux).

These files assume that the platform trusts a Microsoft Certificate in the KEK (Key Exchange Key).

Listed are some common mistakes but may not document all possible outcomes.

> *In all assumptions Secure Boot is enabled*

| Assumption                                                                         | Effect                                                   |
|------------------------------------------------------------------------------------|----------------------------------------------------------|
| Boot media is not updated                                                          | System presents "EFI_SECURITY_VIOLATION" dialog to user  |
| Boot media is updated, but enforcement mechanism (e.g. bitlocker) is not suspended | System goes into "Bitlocker recovery"                    |
| Boot media is updated, but Cred Guard is not suspended                             | System loses access to stored creds                      |

See https://learn.microsoft.com/windows/security/identity-protection/credential-guard/

There are currently two variants of the signed files but these may change over time:

1. Traditional Hash based revocation
    1. Most compatible and safe but does not protect against all known issues
2. 'Optional' Certificate and SVN based revocation and DB Update
    1. Provides the best protection but requires new 2023 Boot media.
    2. Some OEM UEFI implementations have trouble with DB Update
        1. [For this reason it is not recommended at this time to perform this manually](https://support.microsoft.com/en-us/topic/how-to-manage-the-windows-boot-manager-revocations-for-secure-boot-changes-associated-with-cve-2023-24932-41a975df-beb2-40c1-99a3-b3ff139f832d).