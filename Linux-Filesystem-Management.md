This section walks you through essential Linux filesystem commands, with practical examples you can try inside a container or virtual machine. Tools covered: `fdisk`, `mkfs`, `fsck`, `mount`, `fstab`, and `umount`.

## 1. Inspect Disks with `fdisk`

`fdisk` is used for viewing and editing disk partition tables.

### List All Disks and Partitions

```bash
root@9cc454c40622:/# fdisk -l
```

> Lists all disk devices and partitions with size and format.

### Show Version

```bash
root@9cc454c40622:/# fdisk -v
```

> Display version of `fdisk`.

### Show Disk Size in 1K Blocks

```bash
root@9cc454c40622:/# fdisk -s /dev/sda
```

> Displays disk size in kilobytes.

### Dump Partition Table

```bash
root@9cc454c40622:/# fdisk -d /dev/sda
```

> Outputs the current partition table in a readable format.

### Create a New Partition (Interactive)

```bash
root@9cc454c40622:/# fdisk /dev/sdb
```

Follow the prompts:

```
Command (m for help): n
Partition type: primary
...
```

### Print Partition Table

```bash
root@9cc454c40622:/# fdisk -p /dev/sdb
```

> Prints the current partition table (like `-l`, but cleaner format).

## 2. Format Partitions with `mkfs`

Use `mkfs` to create a new filesystem on a partition.

### Show Version and Supported Filesystems

```bash
root@9cc454c40622:/# mkfs -V
```

### Format with Specific Filesystem Type

```bash
root@9cc454c40622:/# mkfs -t ext4 /dev/sdb1
```

> Formats the partition with `ext4`.

### Check for Bad Blocks During Format

```bash
root@9cc454c40622:/# mkfs -c /dev/sdb1
```

### Assign a Volume Label

```bash
root@9cc454c40622:/# mkfs -t ext4 -L MYDISK /dev/sdb1
```

### Verbose Mode

```bash
root@9cc454c40622:/# mkfs -v /dev/sdb1
```

> Shows detailed output of the formatting process.

## 3. Check and Repair with `fsck`

`fsck` is used to check the integrity of filesystems and repair errors.

### Check All Filesystems in `/etc/fstab`

```bash
root@9cc454c40622:/# fsck -A
```

### Dry Run (No Changes)

```bash
root@9cc454c40622:/# fsck -N -A
```

> Show what would be done without actually doing it.

### Run Checks in Parallel

```bash
root@9cc454c40622:/# fsck -P
```

### Skip Root Filesystem

```bash
root@9cc454c40622:/# fsck -R
```

> Use in combination with `-A`.

### Verbose Output

```bash
root@9cc454c40622:/# fsck -V -A
```

### Auto-Repair Without Prompting

```bash
root@9cc454c40622:/# fsck -y /dev/sdb1
```

### Read-Only Mode

```bash
root@9cc454c40622:/# fsck -n /dev/sdb1
```

### Interactive Repair

```bash
root@9cc454c40622:/# fsck -r /dev/sdb1
```

## 4. Mount Filesystems with `mount`

### Help and Version

```bash
root@9cc454c40622:/# mount -h
root@9cc454c40622:/# mount -V
```

### Mount All Entries from `/etc/fstab`

```bash
root@9cc454c40622:/# mount -a
```

### Test Mount (No Actual Mounting)

```bash
root@9cc454c40622:/# mount -f -t ext4 /dev/sdb1 /mnt/test
```

### Verbose Output

```bash
root@9cc454c40622:/# mount -v /dev/sdb1 /mnt/test
```

### Mount Read-Only

```bash
root@9cc454c40622:/# mount -r /dev/sdb1 /mnt/test
```

### Mount Read-Write

```bash
root@9cc454c40622:/# mount -w /dev/sdb1 /mnt/test
```

### Specify Filesystem Type

```bash
root@9cc454c40622:/# mount -t ext4 /dev/sdb1 /mnt/test
```

### Use Custom Mount Options

```bash
root@9cc454c40622:/# mount -o noexec,nosuid /dev/sdb1 /mnt/test
```

## 5. Persistent Mounts with `/etc/fstab`

The `/etc/fstab` file defines persistent mounts for devices.

### Example Entry

```
UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx /mnt/data ext4 defaults 0 2
```

> Use `blkid` to find the UUID for a device.

### Test `fstab` Entries

```bash
root@9cc454c40622:/# mount -a
```

> Useful after editing `/etc/fstab`.

## 6. Unmount Filesystems with `umount`

### Unmount by Mount Point

```bash
root@9cc454c40622:/# umount /mnt/test
```

### Unmount by Device

```bash
root@9cc454c40622:/# umount /dev/sdb1
```

### Do Not Write to `/etc/mtab`

```bash
root@9cc454c40622:/# umount -n /mnt/test
```

### Verbose Output

```bash
root@9cc454c40622:/# umount -v /mnt/test
```

### Unmount All from `/etc/mtab` (Excludes Root)

```bash
root@9cc454c40622:/# umount -a
```

### Unmount by Filesystem Type

```bash
root@9cc454c40622:/# umount -t ext4 -a
```


## Summary

| Command  | Description             | Key Options                                                      |
| -------- | ----------------------- | ---------------------------------------------------------------- |
| `fdisk`  | Partitioning tool       | `-l`, `-v`, `-s`, `-d`, `-n`, `-p`                               |
| `mkfs`   | Format partitions       | `-V`, `-t`, `-c`, `-l`, `-v`                                     |
| `fsck`   | Filesystem check        | `-s`, `-t`, `-A`, `-N`, `-P`, `-R`, `-V`, `-a`, `-r`, `-n`, `-y` |
| `mount`  | Mount partitions        | `-h`, `-V`, `-a`, `-f`, `-n`, `-r`, `-w`, `-t`, `-o`, `-v`       |
| `fstab`  | Persistent mount config | (manual edits)                                                   |
| `umount` | Unmount partitions      | `-n`, `-v`, `-a`, `-t`                                           |