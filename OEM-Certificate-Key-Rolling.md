# OEM Certificate Key Rolling

## Secure Boot Certificate Key Rolling

### Background: Industry-Wide Secure Boot Key Update

After 15 years of operation, the Secure Boot ecosystem is undergoing its first comprehensive certificate key rotation. This critical security update requires coordinated efforts across the entire technology ecosystem, including hardware manufacturers, operating system vendors, and firmware developers.

This industry-wide initiative ensures continued security and trust in the boot process while maintaining compatibility across diverse platforms and operating systems.

There are a few actions that are needed by the ecosystem (OEMs, IHVs, etc):

1. [Update the factory defaults](#update-factory-defaults-for-oems)
2. [Create a PK signed KEK payload](#kek-update-process-using-secureboot-objects-repository)
3. [Contribute the PK signed KEK Payloads](#oem-contribution-overview)

## Update Factory Defaults for OEMs

OEMs are asked to perform firmware updates that include the updated certificates in the factory defaults. These defaults are accessible through your platform's UEFI settings interface (BIOS menu).

### Critical Requirements for OEMs

> ⚠️ **CRITICAL**: OEMs **MUST NOT** modify the active Secure Boot variables on a shipped production device during normal operation.

**Do NOT change these active Secure Boot variables:**

- `"PK"` (Platform Key)
- `"KEK"` (Key Exchange Key)
- `"db"` (Signature Database)
- `"dbx"` (Forbidden Signature Database)

**Why this matters:** Modifying these variables will break full disk encryption because they are key components of SRTM PCR measurements.

#### What OEMs Should Do Instead

1. **Update factory defaults only**: Modify the certificate templates in your firmware's factory default settings through a firmware update (Provide the firmware update through Windows Update, LVFS, or OEM specified update mechanism if applicable)
2. **Preserve reset functionality**: Ensure that when users reset Secure Boot through your OEM-specific mechanism, the correct updated certificates for your platform are applied
3. **Follow OS compatibility guidelines**: Implement the instructions below to ensure your certificates are properly recognized by operating systems (Windows, Linux) during system updates without breaking Full Disk Encryption

## KEK Update Process Using SecureBoot Objects Repository

### KEK Update Overview

This section provides example instructions for updating Key Exchange Keys (KEK) using the Microsoft SecureBoot Objects repository tools. These are not the only supported methods, and you are free to use your own tooling.
Where possible this document will try to be OS agnostic. However Windows users are free to use [Windows Tooling](https://learn.microsoft.com/en-us/powershell/module/secureboot/format-securebootuefi?view=windowsserver2025-ps) and Linux users are free to use [fwupd](https://fwupd.org/) or [Linux Tooling](https://man.archlinux.org/man/efivar.1.en).

This section is only an example of one method that may be used.

### KEK Update Prerequisites

1. **Clone the SecureBoot Objects Repository**:

   ```powershell
   git clone https://github.com/microsoft/secureboot_objects.git
   cd secureboot_objects
   ```

2. **Install Python Dependencies**:

   ```powershell
   pip install -r pip-requirements.txt
   ```

3. **Required Certificates**:
   - Your Platform Key (PK)'s Private Key
   - Access to the latest KEK certificates from the repository

### Step 1: Download Required Components

You may use the repository's current **unsigned** release:

```powershell
# Get the latest UNSIGNED release for KEK updates (OEMs need to sign with their own PK)
$latestVersion = "v1.5.1"  # Check releases page for current version (NOT the -signed version)
$architecture = "x64"  # architecture does not matter for certificates

# Download the unsigned release
Invoke-WebRequest -Uri "https://github.com/microsoft/secureboot_objects/releases/download/$latestVersion/edk2-$architecture-secureboot-binaries.zip" -OutFile "secureboot-unsigned.zip"
Expand-Archive -Path "secureboot-unsigned.zip" -DestinationPath ".\unsigned-release"
```

### Step 2: Generate Signable KEK Update Using Repository Tools

Use the repository's `auth_var_tool.py` to create the signable content:

```powershell
# Navigate back to the repository root
cd ..

# Create output directory
New-Item -ItemType Directory -Force -Path ".\kek-update"

# Generate the signable KEK update file
python .\scripts\auth_var_tool.py format KEK 8be4df61-93ca-11d2-aa0d-00e098032b8c "NV,BS,RT,AT,AP" .\unsigned-release\MicrosoftAndThirdParty\Firmware\KEK.bin --timestamp 2010-03-06T19:17:21Z --output-dir .\kek-update

# This creates:
# - KEK.signable.bin (equivalent to using Format-SecureBootUEFI)
# - KEK.receipt.json (metadata for signature attachment)
```

### Step 3: Sign the KEK Update

Absolutely **DEFER** to your signing team. This was not writen by an expert on signing and is only an example.

#### Option A: Direct Signing with PFX File (Not recommended)

```powershell
# Sign directly with your Platform Key PFX file
python .\scripts\auth_var_tool.py sign KEK 8be4df61-93ca-11d2-aa0d-00e098032b8c "NV,BS,RT,AT,AP" .\unsigned-release\MicrosoftAndThirdParty\Firmware\KEK.bin --pfx-file .\path\to\your\PlatformKey.pfx --timestamp 2010-03-06T19:17:21Z --output-dir .\kek-update
```

#### Option B: External Signing (Recommended for Production)

> **Note**: This option requires SignTool.exe from the Windows SDK

```powershell
# Step 1: Create signable data (already done in Step 2)
# Step 2: Sign using SignTool (or Openssl or sbsign)
# Production method using certificate thumbprint from certificate store
signtool.exe sign /v /p7ce DetachedSignedData /p7co "1.2.840.113549.1.7.1" /fd SHA256 /sha1 <PlatformKey_Certificate_Thumbprint> /p7 .\kek-update .\kek-update\KEK.signable.bin

# Alternative: Using PFX file (less secure for production)
# signtool.exe sign /v /p7ce DetachedSignedData /p7co "1.2.840.113549.1.7.1" /fd SHA256 /f .\path\to\PlatformKey.pfx /p7 .\kek-update .\kek-update\KEK.signable.bin

# Step 3: Attach the signature using the receipt
python .\scripts\auth_var_tool.py sign --receipt-file .\kek-update\KEK.receipt.json --signature-file .\kek-update\KEK.signable.bin.p7 --output-dir .\kek-update
```

If you do not wish to download the full SDK you may download SignTool.exe on its own from the Symbol Server. However this is not recommended for production.

```bash
curl.exe -L -A "Microsoft-Symbol-Server/10.0.0.0" https://msdl.microsoft.com/download/symbols/signtool.exe/910D667173000/signtool.exe -o signtool.exe
```


### Step 5: (Optional) Describe the KEK Update

You may use the `auth_var_tool.py describe` command to verify the payload that was just generated.
The `describe` command will attempt to print out all available information contained in the binary file.

```powershell
# Verify the created authenticated variable
python .\scripts\auth_var_tool.py describe .\kek-update\KEK.authvar.bin --output-dir .\kek-update

# Check the description file for correctness
Get-Content .\kek-update\KEK.authvar.bin.authvar.txt
```

### Step 6: Apply the KEK Update

Ensure that your KEK payload works on a system you intend to target. This means that the system's platform key (the public certificate) matches the certificate used to sign.

#### Method 1: Using Windows (BitLocker-aware)

> **Requires**: Administrator privileges and UEFI-compatible system

```powershell
# Apply the KEK update
# Note: This command is BitLocker-aware and will handle PCR resealing automatically
Set-SecureBootUEFI -Name KEK -AppendWrite -ContentFilePath .\unsigned-release\MicrosoftAndThirdParty\Firmware\DefaultKek.bin -SignedFilePath .\kek-update\KEK.signable.bin.p7 -Time 2010-03-06T19:17:21Z
```

If the platform returns `Incorrect authentication data: 0xC0000022` this means that signature validation failed and you will need to review that you used the correct timestamp, attributes, guid, etc.

#### Method 2: Using Linux (fwupd - Recommended)

> **Requires**: Root privileges and fwupd installed

```bash
# Option A: Using fwupd (Recommended - Better UX)
# Install fwupd if not already available using your favorite package manager
sudo apt-get install fwupd        # Ubuntu/Debian
sudo dnf install fwupd            # Fedora/RHEL
sudo pacman -S fwupd              # Arch Linux

# Apply KEK updates automatically (if available through LVFS)
sudo fwupdmgr update

# Option B: Manual KEK installation for testing
# Install a specific KEK blob file
sudo fwupdtool install-blob ./kek-update/KEK.authvar.bin

# Option C: Using efivar (For custom tooling development)
# Install efitools if you need low-level EFI variable access
sudo apt-get install efitools     # Ubuntu/Debian
sudo efi-updatevar -f ./kek-update/KEK.authvar.bin KEK
```

**Linux-specific considerations:**

- **fwupd Integration**: fwupd provides the best user experience and handles dependencies automatically
- **LVFS Distribution**: KEK updates through fwupd can be distributed via the Linux Vendor Firmware Service (LVFS)
- **Encryption**: Linux systems using LUKS encryption may require additional steps to reseal keys
- **Distribution-specific**: Different Linux distributions may have varying tools and requirements

**Common Linux errors:**

- `Permission denied`: Ensure you're running as root and Secure Boot allows variable updates
- `Operation not supported`: Some older systems don't support runtime EFI variable updates
- `Invalid signature`: Verify the KEK was signed with the correct Platform Key for your system
- `fwupd not available`: Install fwupd or fall back to efivar tools for manual management

### Step 7: Reboot

### Step 8: Verification and Testing

Ensure that the new KEK certificate exists.

#### Method 1: Validate with Windows

```powershell
# Option A: Using simple string matching of the "Get-SecureBootUefi" command
[System.Text.Encoding]::ASCII.GetString((Get-SecureBootUEFI KEK).bytes) -match "Microsoft Corporation KEK 2K CA 2023"

# Option B: Install 3rd Party Application https://www.powershellgallery.com/packages/UEFIv2
Get-UEFISecureBootCerts KEK
```

#### Method 2: Validate with Linux

```bash
# Option A: Using fwupd (Recommended)
# Check fwupd security information including Secure Boot status
sudo fwupdmgr security

# List firmware and security devices
sudo fwupdmgr get-devices

# Option B: Using efivar (For detailed EFI variable inspection)
# Verify the KEK update was applied successfully
sudo efi-readvar -v KEK

# Alternative: Check EFI variables directly
ls -la /sys/firmware/efi/efivars/KEK-*
sudo hexdump -C /sys/firmware/efi/efivars/KEK-8be4df61-93ca-11d2-aa0d-00e098032b8c | head
```

### OEM Contribution Overview

OEMs can contribute their Platform Key (PK) signed Key Exchange Keys (KEK) to this repository to ensure proper Secure Boot compatibility across different platforms and operating systems.

### OEM Contribution Prerequisites

Before submitting a pull request, ensure you have:

1. **Valid PK signed KEK payload (KEK Update)**: See [Create a PK signed KEK payload](#kek-update-process-using-secureboot-objects-repository)

2. **Test Results**: Validation that your certificates work correctly with Windows and/or Linux boot processes

### Submission Process

#### Step 1: Validation Requirements

Before submitting verify that your payload was successful on Windows and/or Linux.

#### Step 2: Submit Pull Request

1. **Fork the Repository**: Create a fork of the `microsoft/secureboot_objects` repository
2. **Create Feature Branch**: Use the naming convention `PostSignedObjects/KEK/<your-oem-name>`
3. **Add Certificate Files**: Place your files in the appropriate directory structure using the name `KEKUpdate_<filename without spaces>.bin
4. Update the [kek_update_map.json](https://github.com/microsoft/secureboot_objects/blob/main/PostSignedObjects/KEK/kek_update_map.json) (You may use [get_auth_var_signing_certificate.py](https://github.com/microsoft/secureboot_objects/blob/main/scripts/examples/get_auth_var_signing_certificate.py) to get the relevant information)
5. **Submit Pull Request**: Create a PR with the following title

```md
[Secure Boot KEK Update] <OEM Name> PK-Signed KEK Update
```

### Pull Request Template

Use the following template for your pull request description:

```markdown
## OEM Certificate Submission

**OEM Name**: [Your Company Name]
**Contact Email**: [security-contact@yourcompany.com]

### Certificate Details
- **Platform Key Thumbprint**: [SHA-256 thumbprint]
- **Expiration Date**: [YYYY-MM-DD]

### Testing Completed
- [ ] Windows validation
- [ ] Linux validation

### Security Review
- [ ] No known security issues

### Additional Notes
[Any additional information about the certificates or implementation]
```

### Review Process

Appropriate maintainers will review and will notify internal and external counterparts to ensure that the package is distributed across Windows and Linux.

### Support and Contact

For questions about the submission process:

- **Technical Issues**: Open an issue in the repository
- **Security Concerns**: Contact [sbkeyoem@microsoft.com](mailto:sbkeyoem@microsoft.com)
- **General Questions**: Use the repository discussions
