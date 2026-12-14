# Logical Volume Manager
#Linux #LVM #Storage 

Logical Volume Manager (LVM) is a software component that allows for the creation of logical volumes (LVs) on top of physical storage devices such as hard drives or solid-state drives. LVM provides a layer of abstraction between the operating system and the physical storage devices, allowing for more flexibility and dynamic allocation of storage resources.

With LVM, multiple physical storage devices can be combined into a single logical volume, which can then be partitioned into smaller logical volumes called logical partitions or logical volumes (LVs). These LVs can be resized, moved, or even moved to another physical storage device while the system is still running, without affecting the data stored on them.

LVM is commonly used in Linux operating systems but is also available on other platforms. It offers many benefits such as ease of management, improved performance, and enhanced reliability by providing a flexible and resilient storage infrastructure for both physical and virtual environments.
```xml
<img style="float: right;" src="">
```

![LVM Diagram](https://cdn.thegeekdiary.com/wp-content/uploads/2014/10/LVM-basic-structure.png)

## LVM Display commands

### Physical Volume info
```bash
sudo pvdisplay
```

### Volume Group info
```bash
sudo vgdisplay
```

### Logical Voume info
```bash
sudo lvdisplay
```

```bash
sudo lvs
```

## LVM commands

### Turning a HD into a Physical Volume
```bash
sudo pvcreate /dev/<device name>
```

### Adding Physical Volume to a Volume Group
```bash
sudo vgextend <vg-name> /dev/<devide name>
```

### Extending a Logical Volume
In the following example we are just extending the logical volume by 10GB. You can find the LV path with the `df -h` command.
```bash
sudo lvextend -L +10G /dev/mapper/lv--ubuntu-lv--root
```

### Resizing the File System
Once we have extended the Logical Volume, the next step is to rezise the file system, only then we will have this extra space available to use.
```bash
sudo resize2fs /dev/mapper/lv--ubuntu-lv--root
```

### Extending LV (100% Physical Volume)
Here we are extending the LV to take all the available space in the Physical Volume. Also notice the `--resizefs` option, this will resize the file system automatically when the command is run.
```bash
sudo lvextend --resizefs -l +100%free /dev/mapper/lv--ubuntu-lv--root
```

### Adding a new Volume Group and Logical Volume on a new HD
1. Create a Physical Volume.
```bash
sudo pvcreate /dev/sdb
```

2. Create a Volume Group.
```bash
sudo vgcreate vg-extra /dev/sdb
```

3. Create a Logical Volume.
```bash
sudo lvcreate vg-extra -L 5G -n lv-logs
```

4. Format the newly create LV.
```bash
sudo mkfs.ext4 /dev/vg-extra/lv-logs
```

5. Mount the new LV.
```bash
sudo mkdir -p /mnt/extra/logs
sudo mount /dev/vg-extra/lv-logs /mnt/extra/logs
```

6. Set up the system to automatically mount this LV when booting.
```bash
sudo blkid /dev/mapper/vg--extra-lv--logs
```
grab the UUID of the LV. Next create a backup copy of the `fstab` file:
```bash
sudo cp /etc/fstab /etc/fstab.bkp
```
Unmount the LV:
```bash
sudo umnount /mnt/extra/logs
```
Edit the `fstab` file:
```bash
sudo nano fstab
```
Add the following line to the file:
```
UUID=da97eef1-c433-4aca-a765-24af1f05fbce /mnt/extra/logs ext4 defaults 0 2 
```
Test the `fstab` file:
```bash
mount -a
```

## Snapshots
Create a snapshot. In this example we are creting a snapshot of a logical volume "lv-example".
```bash
lvcreate /dev/mapper/vg--extra-lv--example -L 1G -s -n example_snapshot_20230405 
```

Recover a file from a snapshot.
First unmout the LV you want to recover the file from.
```bash
sudo umount /mnt/extra/example
```
Restore the snapshot.
```bash
sudo lconvert --merge /dev/mapper/vg--extra-example_snapshot_20230405
```
Flush the original LV.
```bash
sudo lvchange -an /dev/mapper/vg--extra-lv--example
sudo lvchange -ay /dev/mapper/vg--extra-lv--example
```
Remount the LV.
```bash
sudo mount -a
```

## General Linux commands for displaying storage info

```bash
df -h
```

```bash
lsblk
```

```
cat /etc/fstab
```


---
# Example - # Expanding LVM Storage in Ubuntu Server

## 1. Overview

This document describes the steps taken to expand an existing LVM configuration on an Ubuntu Server VMware virtual machine.

The objective was to increase the root filesystem from **10 GB to approximately 29 GB**, using the remaining available capacity on a 32 GB virtual disk.

### Initial storage configuration

|Component|Device|Initial size|
|---|---|---|
|VMware virtual disk|`/dev/nvme0n1`|32 GB|
|EFI partition|`/dev/nvme0n1p1`|1 GB|
|Boot partition|`/dev/nvme0n1p2`|2 GB|
|LVM partition|`/dev/nvme0n1p3`|10 GB|
|Volume Group|`vg_ubuntu`|10 GB|
|Logical Volume|`lv_root`|10 GB|
|Root filesystem|`/`|10 GB|

The remaining disk capacity was initially unallocated.

---

## 2. Step 1 – Expand the disk partition

The first step was to increase the size of the existing LVM partition (`/dev/nvme0n1p3`) to consume the available free space on the VMware virtual disk.

### Install the growpart utility

```
sudo apt update
sudo apt install cloud-guest-utils
```

### Expand partition 3

```
sudo growpart /dev/nvme0n1 3
```

**Explanation:**

- `/dev/nvme0n1` identifies the physical disk.
    
- `3` identifies the partition number to expand.
    
- `growpart` expands the existing partition into the available contiguous free space.
    

### Verify the partition size

```
lsblk
```

Expected result:

```
nvme0n1        32G disk
├─nvme0n1p1     1G part /boot/efi
├─nvme0n1p2     2G part /boot
└─nvme0n1p3  28.9G part
  └─vg_ubuntu-lv_root
```

At this stage, the partition has grown, but LVM has not yet recognised the additional capacity.

---

## 3. Step 2 – Expand the Physical Volume (PV)

The next step is to tell LVM that the underlying partition has increased in size.

### Execute pvresize

```
sudo pvresize /dev/nvme0n1p3
```

**Explanation:**

`pvresize` updates the Physical Volume metadata to recognise the additional available space on the expanded partition.

There is no need to recreate the Physical Volume or Volume Group.

### Verify the Physical Volume

```
sudo pvdisplay
```

Alternatively:

```
sudo pvs
```

Expected result (approximate):

```
PV             VG        Fmt  Attr PSize   PFree
/dev/nvme0n1p3 vg_ubuntu lvm2 a--  <28.95g 18.95g
```

The Physical Volume now recognises approximately 28.95 GB, with additional free extents available for allocation.

---

## 4. Step 3 – Expand the Logical Volume (LV)

With the Physical Volume expanded, the Volume Group now has additional free capacity.

The next step is to allocate that capacity to the existing root Logical Volume.

### Execute lvextend

```
sudo lvextend -l +100%FREE -r /dev/vg_ubuntu/lv_root
```

**Explanation of the parameters:**

|Parameter|Description|
|---|---|
|`lvextend`|Extends an existing Logical Volume|
|`-l`|Specifies the size in logical extents|
|`+100%FREE`|Allocates all available free extents in the Volume Group|
|`-r`|Automatically resizes the filesystem|
|`/dev/vg_ubuntu/lv_root`|Identifies the target Logical Volume|

**Important:** The `-r` parameter automatically resizes the underlying filesystem. In this case, ext4 was expanded without requiring a separate `resize2fs` command.

### Expected output

```
File system ext4 found on vg_ubuntu/lv_root mounted at /.

Size of logical volume vg_ubuntu/lv_root
changed from <10.00 GiB to <28.95 GiB.

Extending file system ext4...

The filesystem on /dev/vg_ubuntu/lv_root
is now 7587840 (4k) blocks long.

Extended file system ext4 on vg_ubuntu/lv_root.
Logical volume vg_ubuntu/lv_root successfully resized.
```

---

## 5. Step 4 – Verify the final configuration

After completing the expansion, verify each LVM layer.

### Verify block devices

```
lsblk
```

### Verify Physical Volumes

```
sudo pvs
```

### Verify Volume Groups

```
sudo vgs
```

### Verify Logical Volumes

```
sudo lvs
```

### Verify filesystem capacity

```
df -h /
```

---

## 6. Final storage configuration

The resulting configuration was:

|Component|Device|Final size|
|---|---|---|
|VMware virtual disk|`/dev/nvme0n1`|32 GB|
|EFI partition|`/dev/nvme0n1p1`|1 GB|
|Boot partition|`/dev/nvme0n1p2`|2 GB|
|LVM partition|`/dev/nvme0n1p3`|28.95 GB|
|Physical Volume|`/dev/nvme0n1p3`|28.95 GB|
|Volume Group|`vg_ubuntu`|28.95 GB|
|Logical Volume|`lv_root`|28.95 GB|
|Root filesystem|`/`|28.95 GB|

The entire available LVM capacity was allocated to the root Logical Volume, leaving no free extents in the Volume Group.

---

## 7. Understanding the LVM expansion process

The key learning point is that expanding LVM storage involves three distinct operations.

```
Physical Disk
/dev/nvme0n1
       |
       v
Partition Expansion
growpart /dev/nvme0n1 3
       |
       v
Physical Volume Expansion
pvresize /dev/nvme0n1p3
       |
       v
Volume Group
vg_ubuntu
       |
       v
Logical Volume Expansion
lvextend -l +100%FREE -r /dev/vg_ubuntu/lv_root
       |
       v
Filesystem Expansion
ext4
```

### Key takeaways

1. **Partition expansion:** Increasing the partition size does not automatically increase the size recognised by LVM.
    
2. **Physical Volume expansion:** `pvresize` makes LVM aware of the additional partition capacity.
    
3. **Logical Volume expansion:** `lvextend` allocates the newly available capacity to a Logical Volume.
    
4. **Filesystem expansion:** The `-r` option on `lvextend` automatically resizes the filesystem.
    

### Important considerations

- Take a VMware snapshot before experimenting with partition changes.
    
- Ensure the partition has contiguous free space immediately following it before using `growpart`.
    
- Do not confuse Physical Volume capacity with Volume Group free capacity.
    
- Allocating `100%FREE` consumes all remaining free extents in the Volume Group.
    
- Filesystem reduction is more complicated than expansion and requires additional care.
    

**Conclusion:** The root filesystem was successfully expanded from 10 GB to approximately 28.95 GB without reinstalling Ubuntu, recreating the Volume Group or rebuilding the Logical Volume.