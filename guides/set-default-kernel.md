# This guide is to set a default kernel if you make multiple kernels.

> [!NOTE]
This is only for systems using **GRUB** bootloader.

---

## 1. List you GRUB entries in `grub.cfg`
```
# awk -F\' '/menuentry / {print $2}' /boot/grub/grub.cfg 
```

## 2. Set your kernel
Edit `/etc/default/grub` and change `GRUB_DEFAULT` from `0` to full name of desired entry:
```
GRUB_DEFAULT='Advanced options for Arch Linux>Arch Linux, with Linux linux-lts'
```
 ## Regenerate GRUB
 ```
 # grub-mkconfig -o /boot/grub/grub.cfg
 ```

 > [!NOTE]
 This doesn't set a *default* kernel but it automaticaly loads your desired kernel from the *Advanced options*.

<details>
<summary>Reference</summary>
https://bbs.archlinux.org/viewtopic.php?id=257417 <br> 
https://askubuntu.com/questions/599208/how-to-list-grubs-menuentries-in-command-line
</details>
