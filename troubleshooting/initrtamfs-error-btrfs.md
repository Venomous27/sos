# Regenerating the initramfs via `mkinitcpio` gave the following error:

> [!CAUTION]
**only for BTRFS partition system**

## Command ran:
```
$ sudo mkinitcpio -P
```

## Error:
```
==> WARNING: No fsck helpers found. fsck will not be run on boot.
==> Generating module dependencies
==> Creating zstd-compressed initcpio image: '/boot/initramfs-linux.img'
==> WARNING: errors were encountered during the build. The image may not be complete.
```

## Fix:
Install `btrfs-progs`:
```
$ sudo pacman -S btrfs-progs
```

<details>
<summary>Reference</summary>
Arch Wiki: https://bbs.archlinux.org/viewtopic.php?id=282234
</details>
