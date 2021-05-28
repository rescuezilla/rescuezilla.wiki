# Installing Rescuezilla as a rescue partition

This page is for advanced Linux users who want to have Rescuezilla installed as a "rescue partition".

**The recommended approach of using Rescuezilla continues to be to boot from a USB stick**, but it's possible to [configure GRUB2 to boot the Rescuezilla ISO image that resides on a partition of your hard drive](https://www.linuxbabe.com/desktop-linux/boot-from-iso-files-using-grub2-boot-loader). The instructions linked claims to work for both legacy MBR boot and EFI boot, but only with Secure Boot disabled. Here's a [video](https://www.youtube.com/watch?v=Z35zyDpMIMM) describing the same instructions.

## Instructions

I successfully run the instructions on a virtual machine that happened to be using legacy MBR boot. Here's the `/etc/grub.d/40_custom` file with settings relevant for Rescuezilla:

```
#!/bin/sh
exec tail -n +3 $0
# This file provides an easy way to add custom menu entries.  Simply type the
# menu entries you want to add after this comment.  Be careful not to change
# the 'exec tail' line above.

menuentry "Boot Rescuezilla ISO Image from HD" {
  insmod ext2
  set isofile="/home/USERNAME/Downloads/rescuezilla_iso_filename.iso"
  loopback loop (hd0,5)$isofile
  linux (loop)/casper/vmlinuz boot=casper iso-scan/filename=$isofile quiet noeject fastboot toram fsck.mode=skip noprompt splash
  initrd (loop)/casper/initrd.lz
}
```
It's very important the "toram" kernel option is present, as above. Of course you will need to update the ISO file path, and ensure the (hd0,5) points to a device/partition number pair that applies to you. After running `sudo update-grub` and rebooting, select Rescuezilla from your GRUB menu.

On older versions of Rescuezilla, once booted, run eg, `mount -l | grep sd` to see that the internal hard drive containing the ISO image is actually mounted: 
```
/dev/sda5 on /isodevice type ext4 (rw,relatime)
```

Given it was booted using the "toram" kernel option, you can safely unmount this device with:
```
# You will need to run this every single time Rescuezilla is booted using this approach
# Since Rescuezilla v2.2 this step happens automatically.
sudo umount -lrf /isodevice
```
Once this is done, you can use Rescuezilla as normal.