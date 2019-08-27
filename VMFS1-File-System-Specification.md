This file system is designed for virtual disks to be read by GSVM. It is meant as a general-purpose file system and has a variety of limitations. If it does not suit your needs, you may roll your own.

## Boot Sector
The first 512 bytes of the disk must contain the boot sector, even for a non-bootable disk. This file system does not have a field for detecting a non-bootable disk, but you may implement one within your bootstrap code - for example, inserting a variable indicating if it's bootable, or loading a number into AX determining if it's bootable by the caller.

As the boot sector is 512 bytes long, it can be fully loaded in 32-byte chunks in 16 loop cycles. The bootstrap code is limited to 478 bytes, or 59 instructions on the CPU1.

|PART|OFFSET|SIZE|DESCRIPTION|
|----|------|----|-----------|
|Code|0|8 bytes|Jump code to bootstrap|
|Volume label|8|16 bytes|A 16-character ASCII string|
|File system label|24|8 bytes|An 8-character ASCII string|
|Bootstrap code|32|478 bytes|Code to load up in the OS.|
|Boot signature|510|2 bytes|Boot sector signature (BB66h)|

