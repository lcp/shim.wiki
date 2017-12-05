# Introduction

When a vulnerability is found, every distro will release the patch as soon as possible and push it into the update channel. However, the attacker may trick the user to boot the insecure kernel to exploit the system. For the system with Secure Boot, although the admin can add the hashes of the insecure kernels into MokX, it could be burdensome to do this in large scale. Besides, it's almost impossible to obsolete the kernels before a certain version. To solve this problem, we propose to a mechanism called "Security Version".
    
NOTE: To enable Security Version, Secure Boot and MOK are necessary.

# Security Version
## Concept
The basic concept of Security Version is to use a whitelist to record the "version" of the latest known secure linux kernel. If the "version" of the kernel is lower than that in the whitelist, then the kernel is considered as "not secure". The "version" in the whitelist can only be incremented monotonically unless the user decides to lower it.

Below is how shim and grub2 verify the security version.

![Security Version concept](https://lcp.github.io/security-version/sv-concept.png)

Since grub2 uses Verify() in the shim protocol to verify the signature of kernel, we add a new check in Verify() so that shim can verify both the signature and the security version at the same time. If the kernel fails the verification, shim will warn the user and back to grub2 menu.

## Implementation Details
### EFI Stub for Linux kernel
#### x86/x86-64 and ARM64
Although it only takes a few dozens bytes to store the security version, the problem is where to store the data. Since security version is based on UEFI Secure Boot, we utilize the EFI header to help us to locate the security version. Besides the normal code and data sections, the PE/COFF images also contain the special sections for different purposes (e.g. debug, relocation, certificates, etc.). One of the special sections is the resource section. The resource section is a read-only section to index data in a binary-sorted tree structure, and the format can be found in the PE/COFF spec: 

https://msdn.microsoft.com/zh-tw/library/windows/desktop/ms680547(v=vs.85).aspx#the_.rsrc_section

Since the file offset and the size of the resource directory tables are stored in the EFI header, the section can be anywhere in the Linux kernel image file. For convenience, the resource directory tables are appended to .rodata (x86) or init.rodata (ARM64) in the kernel image file. A new directory called "LinuxSV" is created for security version. The bootloader just follows the "LinuxSV" directory to locate the security version.

Here is the content of the struct of security version.

    struct sv_hdr {
        __u16 header_length;
        __u16 security_version;
        __u32 distro_version;
    } __attribute__((packed));
    char *signer;

_header_length_ is the size of _struct sec_hdr_. _distro_version_ is the distro version of this kernel image, and _security_version_ is the security version of this kernel image. _signer_ is a null-terminated string which indicates who releases this kernel image.

For example, if there is a kernel in SLE-15 with the security version 3, then the related fields will be like this:

* Signer Name: SUSE Linux Enterprise
* Distro Version: 1500
* Security Version: 3

### A whitelist in Flash
We will keep a whitelist in SVList, a UEFI BS+NV variable. Since it's a BS only variable, no one can modify it from the operating system. The elements in the list are stored in this way:
    
![security version list](https://lcp.github.io/security-version/list.png)

SVList will be mirrored to SVListRT, a UEFI runtime volatile variable, so the operating system can check the content of SVList.

When the bootloader loads a Linux kernel, it can extract the signer, distro version, and security version from the header and then find if there is a match in SVList.

### Update Security Version list
When grub2 uses shim protocol to verify the kernel, shim will match the signer and distro version. Only the kernel with the higher or equal security version can be booted.

The security version is designed to increase monotonically. There are a few way to update SVList:

1. When SVList doesn't exist, shim create SVList based on the first boot kernel.
2. When booting a kernel with a higher security version, shim updates the existing security version automatically.
3. The RT+NV variable, SVListNew, is created and can be verified with the signature (signed by the built-in key or MOK) in SVListSig (RT+NV). As the design, shim only updates the higher security version or add the one with new signer or distro.
4. When the kernel is rejected, a prompt will show to ask the user if shim should lower the security version or add the new signer/distro.

To make reinstallation easier, shim will reset SVList when it's loaded from a USB stick, DVD, PXE, or HTTP Boot.

If the distro wants to keep the list up-to-date, a system service can be setup to check SVListRT and create SVListNew when necessary.

### Implementation
The implementation of Security Version can be found in my github repo:
* shim: [TO BE IMPLEMENTED]
* mokutil: [TO BE IMPLEMENTED]
* kernel: [PREPARING]

For mokutil, a new command, svlist, is added to create the related variables from OS.

# How to import the Security Version list
Assume that the private key of the signer is "signer.key", the certificate of the signer is "signer.crt", and the CA certificate is ca.der.

1. Prepare the list in the CSV way. ex:

    `$ echo "SUSE Linux Enterprise, 1104, 4, 1201, 5, 1202, 1" > suse.csv`

2. Convert the CSV file into the binary blob:

    `$ svlist --txt suse.csv -e suse.bin`

3. Sign the binary blob

    `$ openssl cms -sign -in suse.bin -binary -out suse.sig -outform der -md sha256 -signer signer.crt -inkey signer.key`

4. Import the list

    `# svlist -i --bin suse.bin -s suse.sig -c ca.der`

NOTE: svlist will verify the signature before importing the list. Besides, If the list is already in SVListRT or SVListNew, then svlist will skip the operation.

5. Reboot the system

If the CA certificate is built in shim or in MOKList, shim will merge the list after verifying the signature.