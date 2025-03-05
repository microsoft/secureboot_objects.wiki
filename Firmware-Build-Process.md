# Setting up the Secure Boot Defaults

Assuming the platform is using the "unsigned" Secure Boot Objects (which are just EFI Signature Lists)

The secure boot binary objects are formatted to the expected UEFI data structures to enable simple
integration into an EDK2 platform.

## Integration Strategies

On Project Mu that uses Stuart:

1. [Platform add's a extdep tracking the secure boot objects](https://github.com/microsoft/mu_tiano_platforms/blob/main/Platforms/QemuQ35Pkg/Binaries/secureboot_binaries_ext_dep.yaml)
2. [Platform add's a plugin to convert the secure boot objects to PCDs](https://github.com/microsoft/mu_tiano_platforms/blob/7cb6636c73e94b0b4f5f90162c13728916b6d7a1/QemuPkg/Plugins/BuildSecurebootPcds/BuildSecurebootPcds.py)
3. [Platform uses the SecureBootKeyStoreLib that uses the PCDs](https://github.com/microsoft/mu_plus/tree/HEAD/MsCorePkg/Library/BaseSecureBootKeyStoreLib)

On Projects that do not use stuart:

1. [Storing them as a Freeform Ffs file](https://github.com/tianocore/edk2/commit/9732659698ed070f23f9aeaeff9a0d040f7fe49a)

## Reduce the attack surface

A careful balance must be considered when providing templates that offer capability and attack
surface reduction.

Each additional certificate or hash increases the attack surface.