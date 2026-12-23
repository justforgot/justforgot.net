---
title: GentooInstall
date: 2026-12-20
---
THIS SCRIPT INSTALLS GENTOO TO ANY PARTITION MOUNTED ON /mnt/gentoo AND /mnt/gentoo/efi THESE MUST BE FORMATTED.

---

## STEP BY STEP GUIDE

---

First grab an ISO from the gentoo website, the preferred and tested ISO is the minimal installation cd available [here](https://www.gentoo.org/downloads/amd64/).

Then follow the ["Preparing the disks"](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Disks) section of the gentoo handbook. Make sure you have a partition mounted to `/mnt/gentoo/efi` and `/mnt/gentoo/`.

`/mnt/gentoo/` will be your target root partition and needs to be at least 32gb in size, while `/mnt/gentoo/efi` is your efi system partition and only needs to be 256mb in size and needs to be formatted to fat32.

Next use the git cli to download the script like so: `git clone https://github.com/justforgot/gentooinstall`

Then run `cd gentooinstall` to enter the newly downloaded folder, and run `chmod +x gentooinstall.sh` to mark the script as executable.

Run `sudo -i` to log in as the root user and run the script like so: `./gentooinstall`

When the script finishes please set a password by first entering the chroot with `arch-chroot /mnt/gentoo` and then running the `passwd` commands which prompts you to enter a password.

---

## TIPS: 

---

To accelerate the installation by a lot on limited hardware edit the script to say `emerge sys-kernel/gentoo-kernel-bin` instead of `sys-kernel/gentoo-kernel`


This script theoretically works on any linux distro with chronyd, wget, tar, arch-chroot, genfstab, and the bash shell installed.

This script uses grub and installs the dist-kernel by default.

Once the script finishes you must set the password for the new installation by first running arch-chroot /mnt/gentoo to enter the chroot. You must then set the password by using the command passwd and choosing a secure password. There are no password requirements besides that it must have one or more characters.

Installing gentoo using the official documentation is suggested as if you do not, you will have no idea how to manage the system after the installation.
