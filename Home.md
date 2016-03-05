Welcome to the qemu-rpi-kernel wiki!

Emulation is a necessary aspect of embedded system development and QEMU is the right open source tool to do so for linux based SBCs.

To emulate RPi on QEMU, you will need these two files. 

* RPi kernel,
* RPi rootfs (which would be a second portion of official .img file).

If you want to emulate newer jessie images with 4.1.x kernel from this repo, you should prepare your image as per given on this [Emulating-Jessie-image-with-4.1.x-kernel](https://github.com/dhruvvyas90/qemu-rpi-kernel/wiki/Emulating-Jessie-image-with-4.1.x-kernel).

You can probably download QEMU by using package manager as well.

* For Ubuntu (generally, and OS based on Debian):

  ```sh
sudo apt-get install qemu
  ```

* For OS X:

  ```sh
brew install qemu
  ```

* For Windows users:

  Grab the latest QEMU from [official Download page](http://wiki.qemu.org/Download).

Once QEMU is installed and you have necessary files for emulation as mentioned above, Follow these particular steps for emulating RPi.

1. Run:

```
qemu-system-arm -kernel kernel-qemu \
                -cpu arm1176 \
                -m 256 \
                -M versatilepb \
                -no-reboot \
                -serial stdio \
                -append "root=/dev/sda2 panic=1 rootfstype=ext4 rw init=/bin/bash" \
                -hda image-file-name.img
```

2. You should get `#` prompt (bash) at the end of processing.

3. Edit `/etc/ld.so.preload` by commenting (with # symbol) the 1st line, `/usr/lib/arm-linux-gnueabihf/libcofi_rpi.so`.

4. Edit `/etc/udev/rules.d/90-qemu.rules` by adding the following lines:

  ```
KERNEL=="sda", SYMLINK+="mmcblk0"
KERNEL=="sda?", SYMLINK+="mmcblk0p%n"
KERNEL=="sda2", SYMLINK+="root"
  ```

5. Run:

  ```
sudo poweroff
  ```

6. Re-emulate by this command, 
`qemu-system-arm -kernel kernel-qemu -cpu arm1176 -m 256 -M versatilepb -serial stdio -append "root=/dev/sda2 panic=1 rootfstype=ext4 rw" -hda image-file-name.img`

Key notes:

1. You can have maximum ram upto 256 only as there's a bug in versatilepb which doesn't allow to emulate more than 256 MB.
2. You might want to set up ssh by adding this extra flag while using QEMU:

```
-redir tcp:2222::22
```

Hope it helps.