# This guide is to quickly install Arch Linux manualy.
I'll just be listing commands and stuff in *TL;DR* way.
This might not be ideal for you but it's how I installed it.

---
## 1. Preparing live USB
#### 1.1 Downloading ISO file\
Download ISO file from https://archlinux.org/download

#### 1.2 Verifying signature\
(will add this soon)

#### 1.3 Making USB bootable\
Plug in the USB and get the it's using:\
```$ lsblk```

#### 1.4 Flash the ISO onto USB using:\
```# dd if=path/to/iso of=path/to/usb```

## 2. Boot the live environment

> [!NOTE]
Make sure you have secure boot turned off.

#### 2.1 Boot the USB/
Plug the USB and get into UEFI/BOOT mode by spamming the *boot key*. The boot key varies differently based on motherboard.

#### 2.2 Enter install medium\
Select *Arch Linux install medium* and press Enter to enter the installation environment.

## 3. Installation

#### 3.1 Set the console keyboard layout and font\
The default console keymap is US Which I use, so I skipped this step.

#### 3.2 Connect to the internet (wifi)

1. I used *iwctl*\
```$ iwctl```

2. First, if you do not know your wireless device name, list all Wi-Fi devices:\
```[iwd]# device list```

3. Search for available networks (note that this command will not output anything):/
```[iwd]# station name scan```
*name* is your wireless device's name.

4. You can then list all available networks:\
```[iwd]# station name get-networks```

5. Finally, to connect to a network:\
```[iwd]# station name connect SSID```
*SSID* is wifi's name you want to connect to. It will ask for password, type it and you're connected to internet.

6. Verify your connection:/
```# ping ping.archlinux.org```
If you see the pings, you're connected to internet. Terminate the command using `CTRL^C`.

#### 3.2 Update the system clock

1. Use timedatectl to ensure the system clock is synchronized:\
```# timedatectl```

2. List time zone:\
```# timedatectl list-timezones```

3. Set time zone:\
Set your respective timezone from the list:\
```# timedatectl  set-timezone [TIMEZONE]```

4. Check it:\
```# timedatectl status```

#### 3.3 Patition the disks

1. Get your disk name using:\
```# lsblk```

2. The following partitions are required for a chosen device:

- One partition for the root directory /.
- For booting in UEFI mode: an EFI system partition.

I used *cfdisk* to partition my disk:\
```# cfdisk /dev/the_disk_to_be_partitioned```
Sorry but I don't know how to mention to use *cfdisk*. I'd suggest watching YouTube tutorial for it.

#### 3.4 Format the partitions

1. I use *btrfs* file type for root:/
```# mkfs.btrfs /dev/root_partition```

2. Format EFI system partition to FAT32:/
```# mkfs.fat -F 32 /dev/efi_system_partition```

#### 3.5 Mount the file systems

1. Mount the root volume to /mnt:\
```# mount /dev/root_partition /mnt```

2. Mount the EFI system partition to /mnt/boot/efi:\
```# mount --mkdir /dev/efi_system_partition /mnt/boot/efi```

#### 3.6 Installing essential packages

```# pacstrap -K /mnt base linux-lts linux-firmware sof-firmware vim networkmanager grub efibootmgr base-devel linux-lts-headers```

#### 3.7 Configure the system

1. Fstab\
```# genfstab -U /mnt >> /mnt/etc/fstab```

2. Chroot\
```# arch-chroot -S /mnt```

3. Time\
```# ln -sf /usr/share/zoneinfo/Area/Location /etc/localtime```\
```# hwclock --systohc```

4. Localization\
Edit `/etc/locale.gen` and uncomment the UTF-8 locales you will be using. Generate the locales by running:\
```# locale-gen```

5. Create the locale.conf file, and set the LANG variable accordingly:\
```# vim /etc/locale.conf```\
Example: `LANG=en_US.UTF-8`

6. Set hostname using:\
```# vim /etc/hostname```\
Example: `yourhostname`

#### 3.8 Initramfs

```# mkinitcpio -P```

#### 3.9 Root password

```# passwd```

#### 3.10 Boot loader

1. Install GRUB on EFI system partition:\
```# grub-install /dev/efi_system_partition```

2. Generate GRUB config:\
```# grub-mkconfig -o /boot/grub/grub.cfg```

#### 3.11 Reboot

1. Exit chroot:\
```# exit```

2. Unmount all partitions:\
```# umount -a```

3. Reboot:\
```# reboot```

## 4. Post-installation

#### Work in progress lmao
