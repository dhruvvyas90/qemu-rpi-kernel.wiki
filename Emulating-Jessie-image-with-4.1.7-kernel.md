To emulate Jessie image with 4.1.7 kernel in this repo, steps differ slightly compared to a lot of (and standard) wheezy emulating guides on the internet.

In order to prepare your image for the first time, you will need a Linux box (or any other OS that can mount an ext4 file from a `.img` file).

I'm assuming that you have:

1. Latest jessie image
2. 4.1.7 qemu-kernel for versatilepb.

**Steps:**

1. `mount -v -o offset-62914560 -t ext4 <your-image-file.img> /path/to/mnt/`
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
