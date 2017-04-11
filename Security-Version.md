# Introduction

When a vulnerability is found, every distro will release the patch as soon as possible and push it into the update channel. However, the attacker may trick the user to boot the insecure kernel to exploit the system. For the system with Secure Boot, although the admin can add the hashes of the insecure kernels into MokX, it could be burdensome to do this in large scale. Besides, it's almost impossible to obsolete the kernels before a certain version. To solve this problem, we propose to a mechanism called "Security Version".
    
To enable Security Version, Secure Boot and MOK are necessary.

# Security Version
## Concept
The basic concept of Security Version is to use a whitelist to record the "version" of the latest known secure linux kernel. If the "version" of the kernel is lower than that in the whitelist, then the kernel is considered as "not secure". The "version" in the whitelist can only be incremented monotonically unless the user decides to lower it.

Below is how shim and grub2 verify the security version.

![Security Version concept](https://lcp.github.io/security-version/sv-concept.png)

Since grub2 uses Verify() in the shim protocol to verify the signature of kernel, we add a new check in Verify() so that shim can verify both the signature and the security version at the same time. If the kernel fails the verification, shim will warn the user and back to grub2 menu.

## Implementation Details
### Fields in the PE-COFF header
In the EFI(PE-COFF) header, there are 4 unused fields:

    UINT16 MajorOperatingSystemVersion
    UINT16 MinorOperatingSystemVersion
    UINT16 MajorImageVersion
    UINT16 MinorImageVersion

Those fields are mainly for the executable files and libraries in Windows NT or higher. They are ignored in UEFI. Thus, we can redefine those fields:
    
* **Signer Name:** MajorOperatingSystemVersion + MinorOperatingSystemVersion
* **Distro Version:** MajorImageVersion
* **Security Version:** MinorImageVersion

For example, we can use this to represent the SLE-12-SP2 kernel with security version 0:

* Signer Name: 'S' 'U' 'S' 'E'
* Distro Version: 0x1202
* Security Version: 0

Then, we will keep a white list in SVList, a UEFI BS+NV variable. Since it's a BS only variable, no one can modify it from the operating system. The elements in the list are stored in this way:
    
    [Signer 1][Distro version 1 ][Security version 1 ][Distro version 2][Security version 2]
    [Signer 2][Distro version 1'][Security version 1']
    ...

SVList will be mirrored to SVListRT, a UEFI runtime volatile variable, so the operating system can check the content of SVList.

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
* shim: https://github.com/lcp/shim/tree/svlist
* mokutil: https://github.com/lcp/mokutil/tree/svlist
* kernel: https://github.com/lcp/kernel/commits/sv-config-upstream

For mokutil, a new command, svlist, is added to create the related variables from OS.

The script to modify the PE-COFF fields is also available in

https://github.com/lcp/uefi-fun/blob/master/efiheader/efiversion.pl

# How to import the Security Version list
Assume that the private key of the signer is "signer.key", the certificate of the signer is "signer.crt", and the CA certificate is ca.der.

1. Prepare the list in the CSV way. ex:

    `$ echo "SUSE, 0x1104, 4, 0x1201, 5, 0x1202, 1" > suse.csv`

2. Convert the CSV file into the binary blob:

    `$ svlist --txt suse.csv -e suse.bin`

3. Sign the binary blob

    `$ openssl cms -sign -in suse.bin -binary -out suse.sig -outform der \`  
    `          -md sha256 -signer signer.crt -inkey signer.key`

4. Import the list

    `# svlist -i --bin suse.bin -s suse.sig -c ca.der`

NOTE: svlist will verify the signature before importing the list. Besides, If the list is already in SVListRT or SVListNew, then svlist will skip the operation.

5. Reboot the system

If the CA certificate is built in shim or in MOKList, shim will merge the list after verifying the signature.