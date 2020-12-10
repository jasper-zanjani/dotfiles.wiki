<!-- Disk commands -->
[blkid]: #blkid '```&#10;$ blkid&#10;```&#10;Display label and UUIDs of block devices.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 51'
[cryptsetup]: #cryptsetup '```&#10;$ cryptsetup&#10;```&#10;Encrypt a whole disk'
[dd]: #dd '```&#10;$ dd&#10;```&#10;Convert and copy files, operating directly on block devices rather than through the filesystem layer&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 95'
[dm-crypt]: #dm-crypt '```&#10;$ dm-crypt&#10;```&#10;Disk encryption subsystem which serves as the backend to `cryptsetup`'
[dumpe2fs]: #dumpe2fs '```&#10;$ dumpe2fs&#10;```&#10;Display filesystem metadata&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 122'
[e2fsck]: #e2fsck '```&#10;$ e2fsck&#10;```&#10;Execute filesystem-specific utilities (executed by `fsck`)&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 121'
[e2label]: #e2label '```&#10;$ e2label $DEVICE $NAME&#10;```&#10;Create an image of important metadata for an ext3 filesystem; Assign label `$NAME` to `$DEVICE`&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 53'
[eject]: #eject '```&#10;$ eject&#10;```&#10;Eject removable media, such as a floppy disk or CD-ROM&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 74'
[fdformat]: #fdformat '```&#10;$ fdformat $DEVICE&#10;```&#10;Format floppy disks and PCMCIA memory cards&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 81'
[fdisk]: #fdisk '```&#10;$ fdisk&#10;```&#10;Text-based program used to manipulate or display the partition table for block devices.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 145'
[fsck]: #fsck '```&#10;$ fsck $FILESYSTEM&#10;```&#10;Check `$FILESYSTEM` for errors&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 158'
[fstrim]: #fstrim '```&#10;$ fstrim&#10;```&#10;Discard unused blocks on a mounted filesystem'
[gdisk]: #gdisk '```&#10;$ gdisk&#10;```&#10;Interactive tool that allows you to display and modify GUID partition tables&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 114'
[hdiutil]: #hdiutil '```&#10;$ hdiutil&#10;```&#10;Manipulate disk images'
[hdparm]: #hdparm '```&#10;$ hdparm&#10;```&#10;Get/set SATA/IDE device parameters'
[ioping]: #ioping '```&#10;$ ioping&#10;```&#10;Perform simple latency tests on a disk&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 288'
[lsblk]: #lsblk '```&#10;$ lsblk&#10;```&#10;Display information about all block devices'
[mdadm]: #mdadm '```&#10;$ mdadm&#10;```&#10;Create and manager software RAID devices&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 45'
[mke2fs]: #mke2fs '```&#10;$ mke2fs&#10;```&#10;Create ext2/ext3/ext4 filesystems.&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 121'
[mkfs]: #mkfs '```&#10;$ mkfs&#10;```&#10;Deprecated frontend program for filesystem-specific creation tools such as `mkfs.ext2` and `mkfs.msdos`, which are in turn linked to `mke2fs` and `mkdosfs`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 149'
[mkswap]: #mkswap '```&#10;$ mkswap&#10;```&#10;Format a partition as a swap device&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 293'
[mount]: #mount '```&#10;$ mount&#10;```&#10;Mount filesystems into the filesystem hierarchy&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 163'
[mt]: #mt '```&#10;$ mt&#10;```&#10;Control magnetic tape drive operation; operates on environment variable `$TAPE`'
[parted]: #parted '```&#10;$ parted&#10;```&#10;Interactive tool that allows you to display and modify both traditional and GUID partition tables.&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 115'
[partprobe]: #partprobe '```&#10;$ partprobe&#10;```&#10;Inform system of changes to partition table, typically used after making changes using `fdisk`&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 289'
[partx]: #partx '```&#10;$ partx&#10;```&#10;Utility that provides information on drive partitions to the Linux kernel'
[resize2fs]: #resize2fs '```&#10;$ resize2fs&#10;```&#10;Resize a logical volume&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 52'
[resize4fs]: #resize4fs '```&#10;$ resize4fs&#10;```&#10;Resize ext4 filesystem'
[sfdisk]: #sfdisk '```&#10;$ sfdisk&#10;```&#10;Script-based partition table editor, similar to `fdisk` and `gdisk`; does not interface with GPT format and not designed for large partitions.'
[swapoff]: #swapoff '```&#10;$ swapoff&#10;```&#10;Stop using a swap file or device&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 292'
[swapon]: #swapon '```&#10;$ swapon&#10;```&#10;Take a valid swap device and enable it to be used as virtual memory on the system.&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 117'
[tune2fs]: #tune2fs '```&#10;$ tune2fs $DEVICE&#10;```&#10;Modify tunable parameters on the ext2 or ext3 filesystem on `$DEVICE`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 155'
[umount]: #umount '```&#10;$ umount&#10;```&#10;Unmount filesystems from filesystem hierarchy&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 167'
[vifs]: #vifs '```&#10;$ vifs&#10;```&#10;Safely edit /etc/fstab file'
[xfs_info]: #xfs_info '```&#10;$ xfs_info $DEVICE&#10;```&#10;Display information about the XFS partition&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 157'
[xfs_metadump]: #xfs_metadump '```&#10;$ xfs_metadump&#10;```&#10;Debugging tool that copies the metadata from an XFS filesystem to a file.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 160'
[df]: #df '```&#10;$ df $NAME&#10;```&#10;Report the number of free disk blocks and inodes available on all mounted filesystems or on the given $NAME, which can be a device name, directory name of a mount point, directory, or remote filesystem name&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 56'
[iostat]: #iostat '```&#10;$ iostat&#10;```&#10;Display input/output statistics on devices, including partitions&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 48'
[lvcreate]: #lvcreate '```&#10;$ lvcreate&#10;```&#10;&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 223'
[lvdisplay]: #lvdisplay '```&#10;$ lvdisplay&#10;```&#10;&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 223'
[lvextend]: #lvextend '```&#10;$ lvextend&#10;```&#10;&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 225'
[lvremove]: #lvremove '```&#10;lvremove&#10;```&#10;'
[lvs]: #lvs '```&#10;lvs&#10;```&#10;'
[lvscan]: #lvscan '```&#10;lvscan&#10;```&#10;&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 225'
[mkntfs]: #mkntfs '```&#10;mkntfs&#10;mkfs.ntfs&#10;```&#10;Create an NTFS file system'
[pvcreate]: #pvcreate '```&#10;pvcreate&#10;```&#10;Convert existing devices into LVM physical volumes&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 21'
[pvdisplay]: #pvdisplay '```&#10;pvdisplay&#10;```&#10;Display information about a PV&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 45'
[pvremove]: #pvremove '```&#10;pvremove&#10;```&#10;'
[pvs]: #pvs '```&#10;pvs&#10;```&#10;'
[pvscan]: #pvscan '```&#10;pvscan&#10;```&#10;&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 225'
[vgcreate]: #vgcreate '```&#10;vgcreate&#10;```&#10;&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 222'
[vgdisplay]: #vgdisplay '```&#10;vgdisplay&#10;```&#10;Display information about a VG&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 45'
[vgextend]: #vgextend '```&#10;vgextend&#10;```&#10;Add a PV to an existing VG&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 45'
[vgreduce]: #vgreduce '```&#10;vgreduce&#10;```&#10;Remove a PV from a VG&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 45'
[vgremove]: #vgremove '```&#10;$ vgremove&#10;```&#10;Delete a VG&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 45'
[vgs]: #vgs '```&#10;$ vgs&#10;```&#10;'
[vgscan]: #vgscan '```&#10;vgscan&#10;```&#10;&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 225'

**[Disk](#disk)**
[blkid][blkid] 
[cryptsetup][cryptsetup] 
[dd][dd] 
[df][df] 
[dm-crypt][dm-crypt] 
[dumpe2fs][dumpe2fs] 
[e2fsck][e2fsck] 
[e2label][e2label] 
[eject][eject] 
[fdformat][fdformat] 
[fdisk][fdisk] 
[fsck][fsck] 
[fstrim][fstrim] 
[gdisk][gdisk] 
[hdiutil][hdiutil] 
[hdparm][hdparm] 
[ioping][ioping] 
[iostat][iostat] 
[iscsiadm][iscsiadm] 
[lsblk][lsblk] 
[mdadm][mdadm] 
[mke2fs][mke2fs] 
[mkfs][mkfs] 
[mkntfs][mkntfs]
[mkswap][mkswap] 
[mount][mount] 
[mt][mt] 
[parted][parted] 
[partprobe][partprobe] 
[partx][partx] 
[resize2fs][resize2fs] 
[resize4fs][resize4fs] 
[sfdisk][sfdisk] 
[swapoff][swapoff] 
[swapon][swapon] 
[tune2fs][tune2fs] 
[umount][umount] 
[vifs][vifs] 
[xfs_info][xfs_info] 
[xfs_metadump][xfs_metadump] 

**Logical volume management**
[lvcreate][lvcreate] 
[lvdisplay][lvdisplay] 
[lvextend][lvextend] 
[lvremove][lvremove] 
[lvs][lvs] 
[lvscan][lvscan] 
[pvcreate][pvcreate] 
[pvdisplay][pvdisplay] 
[pvremove][pvremove] 
[pvs][pvs] 
[pvscan][pvscan] 
[vgcreate][vgcreate] 
[vgdisplay][vgdisplay] 
[vgextend][vgextend] 
[vgreduce][vgreduce] 
[vgremove][vgremove] 
[vgs][vgs] 
[vgscan][vgscan] 

### Filesystems
**Index node (inode)** is a data structure that stores all the information about a file except its name and data
Most modern Linux distributions use the `ext4` filesystem, which descends from `ext3` and `ext2`, and ultimately `ext`. Other filesystems in use include `btrfs`, `xfs`, and `zfs`
Source: [<sup>ref</sup>](https://opensource.com/article/18/4/ext4-filesystem "opensource.com: \"Understanding Linux filesystems: ext4 and beyond\"")

#### ext
**Extended File System** was first implemented in 1992 by Remy Card to address limitations in the MINIX filesystem, which was used to develop the first Linux kernel. It could address up to 2GB of storage and handle 255-character filenames and had only one timestap per file.

**ext2** was developed by Remy Card only a year after `ext`'s release as a commercial-grade filesystem, influenced by BSD's Berkeley Fast File System. It was prone to corruption if the system crashed or lost power while data was being written and performance losses due to fragmentation. Nevertheless, it was quickly and widely adopted, and still used as a format for USB drives.

**ext3** was adopted by mainline Linux in 2001 and uses **journaling**, whereby disk writes are stored as transactions in a special allocation, which allows a rebooted system to roll back incomplete transactions. 3 journaling modes: [journal](#ext "lowest risk journaling mode in ext3, writes both data and metadata to journal before commiting it to filesystem"), [ordered](#ext "default journaling mode in ext3, writes metadata to journal but commits data directly to the filesystem"), and [writeback](#ext "least safe journaling mode in ext3, metadata is journaled but data is not")

**ext4** was added to mainline Linux in 2008, developed by Theodore Ts'o, and improves upon `ext3` but is still reliant on old technology.

#### ZFS
- true next-generation filesystem with a problematic license
- **ZFS on Linux (ZOL)** is considered the ugly stepchild of the ZFS community despite the fact that the Linux implementation has the most features and the most community support
- ZFS is too tightly bound to the operation of the kernel to operate in true userspace, and that is why each implementation is different for operating systems 
  - ZFS is too tightly bound to the operation of the kernel to operate in true userspace, and that is why each implementation is different for operating systems 
- ZFS is too tightly bound to the operation of the kernel to operate in true userspace, and that is why each implementation is different for operating systems 
- LU: 284

**B-Tree Filesystem "butter fs"** was adopted by SUSE Enterprise Linux, but support was dropped by Red Hat in 2017.

#### `cryptsetup`
Incorporate full-disk encryption on /dev/sdb1, asking for passphrase twice
```sh
cryptsetup --verify-passphrase luksFormat /dev/sdb1
```
Assign virtual name "storage1" to encrypted disk /dev/sdb1
```sh
cryptsetup luksOpen /dev/sdb1 storage1
```
#### `dd`
Implement a simple CPU benchmark by writing 1 GB of zeroes and piping it to md5sum
```sh
dd if=/dev/zero bs=1M count=1024 | md5sum
```
#### `fdisk`
[fdisk -&#98;]: #fdisk '```&#10;$ fdisk -b&#10;$ fdisk --sector-size&#10;```&#10;Specify the sector size of the disk'
[fdisk -&#66;]: #fdisk '```&#10;$ fdisk -B&#10;$ fdisk --protect-boot&#10;```&#10;Do not erase the beginning of the first disk sector when creating a new disk label.'
[fdisk -&#99;]: #fdisk '```&#10;$ fdisk -c&#10;$ fdisk --compatibility&#10;```&#10;Specify the compatibility mode, "dos" or "nondos" ("nondos" by default)'
[fdisk -&#104;]: #fdisk '```&#10;$ fdisk -h&#10;$ fdisk --help&#10;```&#10;Display help'
[fdisk -&#76;]: #fdisk '```&#10;$ fdisk -L $WHEN&#10;$ fdisk --color $WHEN&#10;```&#10;Colorize output.'
[fdisk -&#108;]: #fdisk '```&#10;$ fdisk -l&#10;$ fdisk --list&#10;```&#10;List the partition tables for the specified devices and then exit.'
[fdisk -&#111;]: #fdisk '```&#10;$ fdisk -o&#10;$ fdisk --output&#10;```&#10;Specify the output columns to print.'
[fdisk -&#115;]: #fdisk '```&#10;$ fdisk -s&#10;$ fdisk --getsz&#10;```&#10;Print the size in 512-byte sectors of each given block device (deprecated in favor of `blockdev`)'
[fdisk -&#116;]: #fdisk '```&#10;$ fdisk -t&#10;$ fdisk --type&#10;```&#10;Enable support only for disklabels of the specified type, and disable support for all other types.'
[fdisk -&#117;]: #fdisk '```&#10;$ fdisk -u $UNIT&#10;$ fdisk --units $UNIT&#10;```&#10;When listing partition tables, show sizes in "sectors" or in "cylinders" ("sectors" by default).'
[fdisk -&#67;]: #fdisk '```&#10;$ fdisk -C $N&#10;$ fdisk --cylinders $N&#10;```&#10;Specify the number of cylinders of the disk'
[fdisk -&#72;]: #fdisk '```&#10;$ fdisk -H $N&#10;$ fdisk --heads $N&#10;```&#10;Specify the number of heads of the disk'
[fdisk -&#83;]: #fdisk '```&#10;$ fdisk -S $N&#10;$ fdisk --sectors $N&#10;```&#10;Specify the number of sectors per track of the disk.'
[fdisk -&#119;]: #fdisk '```&#10;$ fdisk -w $WHEN&#10;$ fdisk --wipe $WHEN&#10;```&#10;Wipe filesystem, RAID, and partition-table signatures from the device, in order to avoid possible collisions.'
[fdisk -&#87;]: #fdisk '```&#10;$ fdisk -W $WHEN&#10;$ fdisk --wipe-partition $WHEN&#10;```&#10;Wipe filesystem, RAID, and partition-table signatures from a newly created partitions, in order to avoid possible collisions.'
[fdisk -&#86;]: #fdisk '```&#10;$ fdisk -V&#10;$ fdisk --version&#10;```&#10;Display version information and exit.'

[fdisk &#97;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): a&#10;```&#10;Toggle a bootable flag'
[fdisk &#98;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): b&#10;```&#10;Edit nested BSD disklabel'
[fdisk &#99;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): c&#10;```&#10;Toggle the DOS compatibility flag'
[fdisk &#100;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): d&#10;```&#10;Delete a partition'
[fdisk &#70;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): F&#10;```&#10;List free unpartitioned space'
[fdisk &#108;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): l&#10;```&#10;List known partition types'
[fdisk &#110;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): n&#10;```&#10;Add a new partition'
[fdisk &#112;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): p&#10;```&#10;Print the partition table'
[fdisk &#116;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): t&#10;```&#10;Change a partition type'
[fdisk &#118;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): v&#10;```&#10;Verify the partition table'
[fdisk &#105;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): i&#10;```&#10;Print information about a partition'
[fdisk &#109;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): m&#10;```&#10;Print the help menu'
[fdisk &#117;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): u&#10;```&#10;Change display/entry units'
[fdisk &#120;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): x&#10;```&#10;Extra functionality (experts only)'
[fdisk &#73;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): I&#10;```&#10;Load disk layout from `sfdisk` script file'
[fdisk &#79;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): O&#10;```&#10;Dump disk layout to `sfdisk` script file'
[fdisk &#119;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): w&#10;```&#10;Write table to disk and exit'
[fdisk &#113;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): q&#10;```&#10;Quit without saving changes'
[fdisk &#103;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): g&#10;```&#10;Create a new empty GPT partition table'
[fdisk &#71;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): G&#10;```&#10;Create a new empty SGI (IRIX) partition table'
[fdisk &#111;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): o&#10;```&#10;Create a new empty DOS partition table.'
[fdisk &#115;]: #fdisk '```&#10;$ fdisk&#10;Command (m for help): s&#10;```&#10;Create a new empty Sun partition table.'

<code>&nbsp;</code>   <code>&nbsp;</code> [`b`][fdisk -&#98;] [`c`][fdisk -&#99;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`h`][fdisk -&#104;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`l`][fdisk -&#108;] <code>&nbsp;</code> <code>&nbsp;</code> [`o`][fdisk -&#111;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`s`][fdisk -&#115;] [`t`][fdisk -&#116;] [`u`][fdisk -&#117;] <code>&nbsp;</code> [`w`][fdisk -&#119;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code>  <br><code>&nbsp;</code>&nbsp;<code>&nbsp;</code> [`B`][fdisk -&#66;] [`C`][fdisk -&#67;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`H`][fdisk -&#72;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`L`][fdisk -&#76;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`S`][fdisk -&#83;] <code>&nbsp;</code> <code>&nbsp;</code> [`V`][fdisk -&#86;] [`W`][fdisk -&#87;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> 

###### Commands

<code>&nbsp;</code>   [`a`][fdisk &#97;] [`b`][fdisk &#98;] [`c`][fdisk &#99;] [`d`][fdisk &#100;] <code>&nbsp;</code> <code>&nbsp;</code> [`g`][fdisk &#103;] <code>&nbsp;</code> [`i`][fdisk &#105;] <code>&nbsp;</code> <code>&nbsp;</code> [`l`][fdisk &#108;] [`m`][fdisk &#109;] [`n`][fdisk &#110;] [`o`][fdisk &#111;] [`p`][fdisk &#112;] [`q`][fdisk &#113;] <code>&nbsp;</code> [`s`][fdisk &#115;] [`t`][fdisk &#116;] [`u`][fdisk &#117;] [`v`][fdisk &#118;] [`w`][fdisk &#119;] [`x`][fdisk &#120;] <code>&nbsp;</code> <code>&nbsp;</code>  <br><code>&nbsp;</code>&nbsp;<code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`F`][fdisk &#70;] [`G`][fdisk &#71;] <code>&nbsp;</code> [`I`][fdisk &#73;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`O`][fdisk &#79;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> 

#### `iscsiadm`
Discover iSCSI targets
```sh
iscsiadm discovery
```
#### `lvcreate`
Create a 20 gigabyte logical volume named "Marketing" from volume group {vg1}
```sh
lvcreate -L 20G vg1 -n Marketing
```
Create logical volume named `lv1` of size 500G from volume group `vg1`
```sh
lvcreate -L 500G vg1 -n lv1
```
#### `lvresize`
Resize existent logical volume {Marketing} in volume group {vg1} to have an additional 10 gigabytes of space
```sh
lvresize -L +10G /dev/vg1/Marketing
```
#### `mkfs`
Create an ext4 filesystem on {partition}
```sh
mkfs -t ext4 partition
```
Specify {filesystemtype} to be created
```sh
mkfs -T filesystemtype
```
#### `partx`
`partx` is a utility that provides information on drive partitions to the Linux kernel. [[12](sources.md)]
Display partition table of a drive
```bash
partx --show /dev/sda
```
Show details of only one partition of a drive
```bash
partx --show /dev/sda1
```
Specify a range of partitions on a drive
```bash
partx -o START, END --nr 10 /dev/sda
```
Add all partitions on a disk to the system
```bash
partx -a /dev/sda
```
Display length in sectors and human-readable size of a partition
```bash
partx -o SECTORS,SIZE /dev/sda1 /dev/sda
```
Remove the last partition
```bash
partx -d --nr -1:-1 /dev/sda
```
Disable headers
```bash
partx -o START -g --nr 5 /dev/sda
```
#### `sfdisk`
Script-based partition table editor, similar to [`fdisk`](#fdisk) and [`gdisk`](#gdisk), which can be run interactively. It does not interface with GPT format, neither is it designed for large partitions. [<sup>ref</sup>][11]

List partitions on all devices

Display size of {partition} or {device}
This command produces the size of {partition} (i.e. `/dev/sda1`) or even {device} (`/dev/sda`) in blocks
```sh
sfdisk -s partition
sfdisk -s device
```
Apply consistency checks to {partition} or {device}
```sh
sfdisk -V partition
sfdisk --verify device
```
Create a partition
```sh
sfdisk device
```
Save sectors changed
This command will allow recovery using the following command
```sh
sfdisk /dev/hdd -O hdd-partition-sectors.save
```
Recovery
Man page indicates this flag is no longer supported, and recommends use of `dd` instead.
```sh
sfdisk /dev/hdd -I hdd-partition-sectors.save
```
### `swapon`
Instruct system to begin using {partition} as a swap file
```sh
swapon partition
```
### `tune2fs`
Adjust various ...
Run `fsck` on {/dev/sdb1} on every boot
```sh
tune2fs -c 1 /dev/sdb1
```
Run `fsck` on {/dev/sda1} at intervals of 60 mounts or 6 months
```sh
tune2fs -c 60 -i 6m /dev/sda1
```
Enable journaling on ext2 partition {/dev/sdc1}
```sh
tune2fs -j /dev/sdc1
```
Assign label "Sales" to logical volume {/dev/vg1/Sales}
```sh
tune2fs -L Sales /dev/vg1/Sales
```
