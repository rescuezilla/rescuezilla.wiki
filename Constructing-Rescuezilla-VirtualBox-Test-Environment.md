# Introduction

This page provides instructions on how to construct a Rescuezilla test environment in VirtualBox. It's mainly aimed developers who want to contribute to Rescuezilla.

Conducting initial testing in a virtual machine environment means a much faster feedback cycle, and provides an avenue to test code paths against hardware that you may not have in your main development machine. Eg, it's unlikely your development machine has an IDE, SATA _and_ NVMe hard drive currently installed.

# VirtualBox configuration

1. Install and launch VirtualBox
    * ```sudo apt-get install virtualbox```
2. Add your current user to the vboxusers group, to enable optional features like USB insertion
    * ```sudo useradd -a -G vboxusers <username>```
3. Launch VirtualBox Create a new Virtual Machine
    * Give it a unique name, such as Ubuntu.Rescuezilla
    * Note: the Type and Version auto-populate which configures aspects of the machine, which may not be what is desired if trying to test Rescuezilla against an unusual environment.
4. Set the VM's memory size.
    * The minimum requirements of Rescuezilla is 1GB, but during development you will likely be installing packages in the non-persistent environment (which all end up on the ramdisk). So 2GB is better.
5. Create a virtual hard disk
    * VDI format, dynamically allocated and small (few gigabytes) is fine
    * This is your SATA drive, /dev/sda
6. Modify your newly created VM
    * If you use a higher resolution monitor, you may wish to boost the Video Memory under the Display submenu
    * **You almost certainly want to add more virtual hard disks**.
    * It's suggested you add other Storage device controllers, such as IDE.
      * Note: For certain drive controllers such as NVMe, the VirtualBox Extension Pack must first be installed. These features have certain license conditions, so make sure to read the EULA.
    * For each of these controllers, remember to add new hard drives.
    * To keep things tidy, you may be worth assigning them a unique capacity each because you will likely be formatting and reformatting the drives.
    * You may wish to enable EFI on the System submenu, Motherboard tab and tick "Enable EFI (special OSes only). Please note that VirtualBox's EFI implementation does not enable Secure Boot verification.
    * Optional: Modify the VirtualBox network settings with eg, a Bridged Adapter, so that your host system can connect to the VM, so you can easily move files between your host system and VM (see below)
7. Once you're ready to boot, start your new VM and select the Rescuezilla ISO image you want to test
8. Once booted, format your virtual harddrives using GParted
10. Optional: You can install an SSH server by first running `passwd ubuntu`, then `apt-get update` and `apt-get install openssh-server`. If you are unfamiliar with VirtualBox network configuration (above), it's worth double checking if your host system can connect to your VM by using `ping`. If you are connectable, you should now be able to use SSH, scp and rsync. Though keep in mind the 'ubuntu' user is unprivileged.
9. You are now be ready to test Rescuezilla

Note: When you shutdown or reboot, the VM optical drive is ejected so don't forget to reselect the disk image.

#### Test cases

TO BE EXPANDED.