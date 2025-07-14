# Secure Boot Workflow: Setup Mode, Key Installation, and Management

STATUS: DRAFT - This document may not cover every scenario. Open an issue for clarifications and questions

> ⚠️ IMPORTANT

**The information and opinions contained in this document are provided "as is" and without any 
warranties or guarantees. This is considered an advanced guide that should only be followed by professionals capable of recovering their system such as an Original Equipment Manufacturer (OEM).**

Risks are as follows:
 - Some implementations of Secure Boot are not well tested outside of what the manufacturer ships
   - The hope with this guide is that firmware vendors may use these tools to test Secure Boot and stress test it to provide better quality firmware.
   - Many (but not all) firmware provided by the largest OEMs allows for expert key management. Particulary those who sell to governments.
- Firmware failures may be unrecoverable and may result in a unrecoverable machine. Please exercise caution when servicing Secure Boot.
- For systems that use Bitlocker, servicing secure boot will alter PCR[7] measurements and will result in a bitlockered machine going through bitlocker recovery.
  It is recommended that bitlocker be suspended during servicing.
- For systems that use VSM, servicing secure boot may result in lost data due to changes in PCR[7] Measurements.
- Certificates authorize certain software to run. Without those certificates you may be unable to boot.
    - Windows CA: Authorizes Windows
    - Third Party CA: Authorizes Linux and Third party Software (Such as your Graphics Card)
        - **If you have a graphics card you likely need the third party CA**

This guide provides step-by-step instructions for managing Secure Boot keys, entering Setup mode, and performing end-to-end Secure Boot configuration based on real-world implementations and [community discussions](https://github.com/microsoft/secureboot_objects/issues/233).

> Note: I'm not familiar with the Linux commands but everything discussed also applies to Linux.

> It's recommended letting the OS service this. Windows does this natively however you may need to install [FWUPD](https://lvfs.readthedocs.io/en/latest/intro.html) if you are on Linux.

## Table of Contents

1. [Understanding Secure Boot Key Hierarchy](#understanding-secure-boot-key-hierarchy)
2. [Entering Setup Mode](#entering-setup-mode)
3. [Key Installation Methods](#key-installation-methods)
4. [Signing and Installing Custom Keys](#signing-and-installing-custom-keys)
5. [DBX Updates and Management](#dbx-updates-and-management)
6. [Troubleshooting Common Issues](#troubleshooting-common-issues)
7. [Additional Resources](#additional-resources)

## Understanding Secure Boot Key Hierarchy

Secure Boot uses a hierarchical key structure:

- **PK (Platform Key)**: Root of trust, typically one key per platform
- **KEK (Key Exchange Key)**: Used to sign database updates
- **DB (Signature Database)**: Contains authorized signatures
- **DBX (Forbidden Signature Database)**: Contains revoked/blocked signatures

```
              ┌─────────────────────────┐                                                                                  
              │                         │                                                                                  
              │    Platform Key (PK)    │    Acts as the trust anchor and is a single X.509 certificate                    
              │                         │                                                                                  
              └────────────┬────────────┘                                                                                  
                           │                                                                                               
                           │                                                                                               
              ┌────────────▼────────────┐                                                                                  
              │                         ├──┐                                                                               
              │ Key Exchange Key (KEK)  │  │                                                                               
              │                         │  │ Multiple X.509 certificates that authorize changes to the signature databases 
              └──┬──────────────────────┘  │                                                                               
                 │                         │                                                                               
                 └────────┬────────────────┘                                                                               
                          │                                                                                                
          ┌───────────────┴───────────────────┐                                                                            
          │                                   │                                                                            
          │                                   │                                                                            
┌─────────▼──────────┐        ┌───────────────▼─────────────┐                                                              
│                    │        │                             ├───┐                                                          
│    Database (DB)   ├───┐    │   Forbidden Database (DBX)  │   │                                                          
│                    │   │    │                             │   │                                                          
└──┬─────────────────┘   │    └───┬─────────────────────────┘   │ Contains signatures of software that should not be truste
   │    Certificates     │        │      Certificates           │                                                          
   │                     │        │                             │                                                          
   ├─────────────────────┤        ├─────────────────────────────┤                                                          
   │                     │        │                             │                                                          
   │    Hashes           │        │      Hashes                 │                                                          
   │                     │        │                             │                                                          
   └─────────────────────┘        └─────────────────────────────┘                                                          
                                                                                                                           
Contains Hashes or Certificates of trusted software                                                                        
```

## Entering Setup Mode

Setup Mode allows you to enroll custom keys and modify the Secure Boot configuration. The methods to enter setup mode are generally custom to the OEM and not always well documented.
Consult your OEM for more information on entering Setup Mode.

### UEFI Firmware Setup

1. Boot into UEFI firmware setup (usually F2, F12, or Del during boot)
2. Navigate to Security settings
3. Find Secure Boot configuration
4. Clear Platform Key (PK) to enter Setup Mode (Ex: On Surface this is Secure Boot Disabled)
5. Save changes and reboot

The system will now boot in setup mode with secure boot disabled.

```powershell
# Check current Secure Boot status
Get-SecureBootPolicy
```

## Key Installation Methods

### Using Pre-built Keys from This Repository

The simplest approach is to use the pre-built keys from the [secureboot_objects repository](https://github.com/microsoft/secureboot_objects/releases). Specifically for Setup mode the easiest method is to use the release
**does not** end in "-signed" (those are used in servicing).

Unfortunately at this time this repo does not provide a self-signed PK. Which means for systems that enforce a requirement for the PK to be self signed the reader will be required to create one for themselves in a safe manner. This will be discussed in [Creating Authenticated Variables For Custom Keys](#creating-authenticated-variables-for-custom-keys), 

Select a release that matches your architecture for my system that's https://github.com/microsoft/secureboot_objects/releases/download/v1.5.1/edk2-x64-secureboot-binaries.zip.

Now you must select a configuration that works for you.
```
    Directory: C:\Users\User\Downloads\edk2-x64-secureboot-binaries

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d----           7/11/2025  1:20 PM                LegacyFirmwareDefaults
d----           7/11/2025  1:20 PM                MicrosoftAndOptionRoms
d----           7/11/2025  1:20 PM                MicrosoftAndThirdParty
d----           7/11/2025  1:20 PM                MicrosoftOnly
-a---           7/11/2025  1:20 PM              6 version
```
For systems such as laptops that only need to boot Windows, the **MicrosoftOnly** configuration may be sufficient.  
> **Note:** This configuration uses the 2023 Windows Production CA and will not allow booting from media signed with the 2011 Windows CA. You must use 2023 or newer Windows boot media.  
> The **LegacyFirmwareDefaults** option trusts both 2011 and 2023 CAs but is considered less secure.

#### Windows Installation Script

```powershell
# Download and run the installation script
PS C:\> .\scripts\windows\InstallSecureBootKeys.ps1 Templates\MicrosoftOnly\Firmware

# Or if you are using a self signed PK
PS C:\> .\scripts\windows\InstallSecureBootKeys.ps1 Templates\MicrosoftOnly\Firmware <path\to\signature.bin.p7>
```
Look at the the files that end in `*.json` to understand what will be installed. Example: `DefaultDb.json`. They should match the template they were built from.

You can verify these with tools like powershell tools [Uefiv2](https://www.powershellgallery.com/packages/UEFIv2/2.3)

The initial time only matters for `SET` payloads. For `APPEND` the time is ignored.

#### Manually Updating Secure Boot (DBX) (Windows)

You can manually update the contents for your system using the official payloads like so:

```powershell
PS C:\> SplitDbxContent.ps1 .\DBXUpdate.bin
Successfully created output file .\signature.p7
Successfully created output file .\content.bin

PS C:\> Set-SecureBootUEFI -Name dbx -ContentFilePath .\content.bin -SignedFilePath .\signature.p7 -Time 2010-03-06T19:17:21Z -AppendWrite
```
> 📝 `Set-SecureBootUEFI`is BitLocker aware and will perform the appropriate BitLocker resealing to avoid a machine going into BitLocker recovery. For manual servicing this is the preferred method.

> ⚠️ This is writing to your machines flash space, if it overfills its possible the machine is unrecoverable. OEMs should test to understand how much flash space they have reserved and ensure that a machine can recover such a situation.

## Custom Key Management

### Prerequisites

- Windows SDK with SignTool (Or you can use the python tool)
- HSM or some secure storage for valid code signing certificates
- Administrative privileges

### Creating Authenticated Variables for Custom Keys

Create a new TOML file that uses your certificates. For testing you can use [CreateTestCerts.ps1](https://github.com/microsoft/secureboot_objects/blob/main/scripts/windows/CreateTestCerts.ps1) 
but **DO NOT USE THESE IN PRODUCTION**. 

Follow the instructions in [Key Installation Methods](#key-installation-methods) to get them installed.

When using your own certificates, you gain the ability to sign custom boot media and control what is trusted by Secure Boot. However, this also means you are solely responsible for managing and revoking those certificates if they become compromised or are no longer needed. Proper key lifecycle management—including timely revocation and updates—is essential to maintain system security.

### Servicing Secure Boot

Note: That all of these instructions can be used for each layer in the SecureBoot Hierarchy. Just note that PK updates must be self signed, KEK updates must be PK signed, and DB / DBX must be KEK signed.

#### Method 1: Using PowerShell

```powershell
# Create unsigned binary for signing
Format-SecureBootUEFI `
  -Name DBX `
  -Algorithm SHA256 `
  -SignatureOwner 6841bdb0-b2af-4079-918f-fe458325d5cd `
  -Hash "2944DA098861619E21B522A642235BB2EC189FF20EF96E100B2FFDD9A39C3416" `
  -SignableFilePath out\to_be_signed.bin `
  -ContentFilePath out\dbx.bin `
  -Time 2010-03-06T19:17:21Z `
  -AppendWrite

# Sign the to-be-signed content
signtool sign /fd sha256 /p7 .\ /p7co 1.2.840.113549.1.7.1 /p7ce DetachedSignedData /a /f "kek.pfx" out\to_be_signed.bin

# Install the signed update
Set-SecureBootUEFI -Name DBX -Time 2010-03-06T19:17:21Z -ContentFilePath dbx.bin -SignedFilePath to_be_signed.bin.p7 -AppendWrite
```

#### Method 2: Using Python Authentication Variable Tool

```powershell
# Create signed authenticated variable
python scripts/auth_var_tool.py sign dbx d719b2cb-3d3a-4596-a3bc-dad00e67656f "NV,BS,RT,AT" DefaultDb.bin kek.pfx --output-dir .

PS C:\> SplitDbxContent.ps1 .\DefaultDb.authvar.bin
Successfully created output file .\signature.p7
Successfully created output file .\content.bin

PS C:\> Set-SecureBootUEFI -Name dbx -ContentFilePath .\content.bin -SignedFilePath .\signature.p7 -Time 2010-03-06T19:17:21Z -AppendWrite
```

#### Method 3: Using Python Authentication Variable Tool and signing with on external machine

On your first machine create the contents and signable file:

```powershell
PS C:> python scripts/auth_var_tool.py format DBX d719b2cb-3d3a-4596-a3bc-dad00e67656f "NV,BS,RT,AT" DefaultDb.bin 
INFO:root:Formatting variable 'DBX' for external signing.
INFO:root:Using current timestamp: 2025-07-11T21:51:56.192155+00:00
INFO:root:Signable data for DBX with GUID: d719b2cb-3d3a-4596-a3bc-dad00e67656f
INFO:root:Signable data saved to: ./DBX.signable.bin
INFO:root:Receipt saved to: ./DBX.receipt.json
INFO:root:To attach a signature later, use: --receipt-file ./DBX.receipt.json
```

On your secure certificate storage machine:

```powershell
# Secure Method
& 'signtool.exe' sign /fd sha256 /p7 .\ /p7co 1.2.840.113549.1.7.1 /p7ce DetachedSignedData /a /f .\DBX.signable.bin <sha1 of cert in store>   
Successfully signed: .\DBX.signable.bin

# Less Secure
& 'signtool.exe' sign /p password /fd sha256 /p7 .\ /p7co 1.2.840.113549.1.7.1 /p7ce DetachedSignedData /a /f KEK.pfx .\DBX.signable.bin
Done Adding Additional Store
Successfully signed: .\DBX.signable.bin
```
Congrats you now have a signature called .\DBX.signable.bin.p7


Now back on machine you're servicing:

```powershell
PS C:\> Set-SecureBootUEFI -Name dbx -ContentFilePath DefaultDb.bin -SignedFilePath .\DBX.signable.bin.p7 -Time 2010-03-06T19:17:21Z -AppendWrite
```

Alternatively, this powershell command is actually doing a little bit of magic. Where it's rebuilding the authenticated variable. If you're going through a C API like SetFirmwareVariableExW in Windows or in firmware you can use the below command to build the authenticated variable:

```powershell
 PS C:\> python .\auth_var_tool.py sign --receipt-file .\DBX.receipt.json --signature-file .\DBX.signable.bin.p7 
```

> ⚠️ The C API is not Bit Locker aware and will cause Bit Locker recovery to trigger

#### Signing an EFI Binary

If you have your own DB (signature database) certificate, you can sign an EFI binary using `signtool`:

```powershell
& 'signtool.exe' sign /fd sha256 /f DB.pfx /p <password> <Path\to\Efi\App>.efi
```

Replace `<password>` with your certificate password and `<Path\to\Efi\App>.efi` with the path to your EFI application.

#### Removing a Signature from an EFI Binary

To remove an existing signature from an EFI binary:

```powershell
& 'signtool.exe' sign remove /s <Path\to\Efi\App>.efi
```

This can be useful if you need to re-sign the binary or distribute it unsigned.

## Additional Resources

### Official Documentation

- [Microsoft Learn: Secure Boot Landing](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/secure-boot-landing?view=windows-11)
- [UEFI Specification](https://uefi.org/specifications)
- [Windows Hardware Compatibility Requirements](https://docs.microsoft.com/en-us/windows-hardware/design/compatibility/)

### Security Guidelines

- [NSA UEFI Secure Boot Customization Guide](https://media.defense.gov/2020/Sep/15/2002497594/-1/-1/0/CTR-UEFI-SECURE-BOOT-CUSTOMIZATION-20200915.PDF)

### Tools and Libraries

- [edk2-pytool-library](https://github.com/tianocore/edk2-pytool-library): Python tools for UEFI development
- [SplitDbxContent PowerShell Module](https://www.powershellgallery.com/packages/SplitDbxContent/1.0): Utility for splitting authenticated variables

### Key Signing Process Overview

The secure boot signing process involves several components:

```
EFI_VARIABLE_AUTHENTICATION_2 Structure:
┌─────────────┬─────────────────┬─────────────┬──────────────────┐
│   EFI_TIME  │ WIN_CERTIFICATE │  SIGNATURE  │       DATA       │
│ Fixed Size  │ Variable Size   │Variable Size│  Variable Size   │
└─────────────┴─────────────────┴─────────────┴──────────────────┘

Where:
- SIGNATURE = ASN.1 SignedData or ContentInfo object
- DATA = EFI_SIGNATURE_LIST containing the actual key/hash data
```

The signature is calculated over the concatenation of:
- Variable name (UTF-16LE encoded)
- Variable GUID (little-endian bytes)
- Variable attributes
- Timestamp
- Payload data

This comprehensive workflow enables secure management of UEFI Secure Boot while maintaining security best practices.