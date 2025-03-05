# What are Secure Boot Objects?

Secure Boot Objects are the files that contain either the initial defaults for a platform or the update files that can apply either the most recent DB or DBX during Secure Boot Maintenance.

Generally, what happens is an OEM (Original Equipment Manufacturer) chooses the defaults for a device when the firmware is built. This is what the firmware will revert to if Secure Boot is ever enabled or disabled. 

Then during Secure Boot enablement those defaults are used.

## Background

There are two forms of secure boot binaries.

1. Unsigned (A.K.A. UEFI EFI Signature Lists)
    1. Historically these are the result of using [SplitDbx.ps1](https://www.powershellgallery.com/packages/SplitDbxContent/1.0)

2. Signed (A.K.A.  Authenticated Variable containing the EFI Signature List)
    1. Historically this is what was available on UEFI.org/revocationlistfile


## UEFI Structures

### EfiSignatureList