To emulate Jessie image with 4.1.7 kernel in this repo, steps differ slightly compared to a lot of (and standard) wheezy emulating guides on the internet.

In order to prepare your image for the first time, you will need a Linux box (or any other OS that can mount an ext4 file from a `.img` file).

I'm assuming that you have:

1. Latest jessie image
2. 4.1.7 qemu-kernel for versatilepb.

**Steps:**

1. `mount -v -o offset=62914560 -t ext4 <your-image-file.img> /path/to/mnt/`
2. `cd /path/to/mnt`
3. `nano ./etc/ld.so.preload`
4. Comment out every entry in it, `Ctrl-x` » `Y` to save and exit
5. `nano ./etc/fstab`
6. Comment out entries containing `/dev/mmcblk`, `Ctrl-x` » `Y` to save and exit
7. `cd ~`
8. `unmount /path/to/mnt`

Once done with this changes, you can emulate it on Qemu by:

> `qemu-system-arm -kernel kernel-qemu-4.1.7-jessie -cpu arm1176 -m 256 -M versatilepb -serial stdio -append "root=/dev/sda2 rootfstype=ext4 rw" -hda <image-file-name.img>`

Hope it helps.

#### Troubleshooting
**Can't mount image**

If you get errors such as `mount: wrong fs type, bad option, bad superblock...`, the offset may be different to those in the above instructions. To get the correct offset, use fdisk, eg:
```
$ fdisk -l 2015-11-21-raspbian-jessie.img
Disk 2015-11-21-raspbian-jessie.img: 3.7 GiB, 3934257152 bytes, 7684096 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0xea0e7380

Device                          Boot  Start     End Sectors  Size Id Type
2015-11-21-raspbian-jessie.img1        8192  131071  122880   60M  c W95 FAT32 (LBA)
2015-11-21-raspbian-jessie.img2      131072 7684095 7553024  3.6G 83 Linux
```
The filesystem (.img2) starts at sector 131072, which equals 512 * 131072 = 67108864 bytes. Use this as the offset, ie. `mount -v -o offset=67108864 -t ext4 <your-image-file.img> /path/to/mnt/`

