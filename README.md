# cool-arch-install-guide
Arch installtion guide i made for myself
# Arch Linux Install — CachyOS ISO

My personal Arch Linux installation procedure using the CachyOS ISO. Written so I can replicate my exact setup from scratch.

**What this sets up:**
- NVMe SSD (`/dev/nvme0n1`), AMD CPU
- XFS root filesystem, FAT32 EFI
- `linux-cachyos` kernel with UKI boot (no bootloader)
- `systemd-networkd` networking, `ananicy-cpp` scheduling, `zram-generator`
- Fish shell, personal tweaks overlay from my dotfiles repo

---

## 1. Live Environment Setup

After booting the CachyOS ISO, before opening a terminal:

- Go to **System Settings → Mouse** and disable mouse acceleration
- Go to **System Settings → Keyboard** and set:
  - Repeat delay: `200`
  - Repeat rate: `35`

Then open a terminal.

---

## 2. Drop Into Root Shell

```bash
sudo -i
```

---

## 3. Wipe & Partition the Drive

Secure-erase the NVMe and open the partition editor:

```bash
nvme format /dev/nvme0n1 -s 1
cfdisk /dev/nvme0n1
```

Inside `cfdisk`:
1. Create a `1G` partition → change type to **EFI System**
2. Create a second partition with the remaining space → change type to **Linux root (x86-64)**
3. **Write** and quit

Set disk variables for the rest of the install:

```bash
export ESP_DISK=/dev/nvme0n1p1
export ROOT_DISK=/dev/nvme0n1p2
```

---

## 4. Format Partitions

```bash
mkfs.vfat -F32 -n ESP $ESP_DISK
mkfs.xfs -L root $ROOT_DISK
```

---

## 5. Mount Partitions

```bash
mount -o noatime $ROOT_DISK /mnt
mount --mkdir -o umask=0077 $ESP_DISK /mnt/efi
```

---

## 6. Rate Mirrors

```bash
cachyos-rate-mirrors
```

---

## 7. Install Base System

```bash
pacstrap -K /mnt base base-devel linux-cachyos linux-firmware vim amd-ucode xfsprogs dosfstools e2fsprogs
```

---

## 8. Generate fstab

```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

---

## 9. Enter Chroot

```bash
arch-chroot /mnt
export PS1="(chroot) ${PS1}"
```

---

## 10. Timezone & Hardware Clock

```bash
ln -sf /usr/share/zoneinfo/Indian/Maldives /etc/localtime
hwclock --systohc
```

---

## 11. Locale

Open `/etc/locale.gen` and uncomment these two lines:

```
en_US.UTF-8 UTF-8
ja_JP.UTF-8 UTF-8
```

```bash
vim /etc/locale.gen
```

Then generate:

```bash
locale-gen
```

---

## 12. System Identity

```bash
systemd-firstboot --prompt
```

Enter the following when prompted in order:

| Prompt | Value |
|--------|-------|
| 1st option | `en_US.UTF-8` |
| 2nd option | `en_US.UTF-8` |
| 3rd option | `us` |
| Hostname | `miraigadget` |

---

## 13. Network Configuration

```bash
vim /etc/systemd/network/20-ethernet.network
```

Paste in:

```ini
[Match]
Name=en*
Name=eth*

[Network]
DHCP=yes
IPv6PrivacyExtensions=yes
```

Enable networking services:

```bash
systemctl enable systemd-resolved.service systemd-networkd.service
```

---

## 14. Add CachyOS Repository

```bash
curl https://mirror.cachyos.org/cachyos-repo.tar.xz -o cachyos-repo.tar.xz
tar xvf cachyos-repo.tar.xz && cd cachyos-repo
./cachyos-repo.sh
cd /
```

---

## 15. Install Additional Packages

```bash
pacman -Sy git zram-generator lua hdparm power-profiles-daemon efibootmgr rtkit ananicy-cpp cachyos-ananicy-rules
```

---

## 16. Apply Personal Tweaks

```bash
git clone https://github.com/LeM0N7103/my-cachyos-tweaks
rm -rf /my-cachyos-tweaks/README.md
cp -rf /my-cachyos-tweaks/* /
```

---

## 17. Enable Services

```bash
systemctl enable ananicy-cpp.service systemd-resolved.service pci-latency.service power-profiles-daemon.service
```

---

## 18. Kernel Command Line

Get the UUID of your root partition:

```bash
blkid /dev/nvme0n1p2
```

Edit the cmdline file, replacing `YOUR-UUID-HERE` with the UUID from the above command:

```bash
vim /etc/kernel/cmdline
```

Contents:

```
root=UUID=YOUR-UUID-HERE rootfstype=xfs rw zswap.enabled=0
```

Copy it for the fallback:

```bash
cp /etc/kernel/cmdline /etc/kernel/cmdline_fallback
```

---

## 19. Configure mkinitcpio for UKI

```bash
vim /etc/mkinitcpio.d/linux-cachyos.preset
```

Make it look exactly like this (comment/uncomment lines as needed):

```ini
# mkinitcpio preset file for the 'linux-cachyos' package

#ALL_config="/etc/mkinitcpio.conf"
ALL_kver="/boot/vmlinuz-linux-cachyos"

PRESETS=('default' 'fallback')

#default_config="/etc/mkinitcpio.conf"
#default_image="/boot/initramfs-linux.img"
default_uki="/efi/EFI/Linux/arch-linux-cachyos.efi"
default_options="--splash /usr/share/systemd/bootctl/splash-arch.bmp"

#fallback_config="/etc/mkinitcpio.conf"
#fallback_image="/boot/initramfs-linux-fallback.img"
fallback_uki="/efi/EFI/Linux/arch-linux-cachyos-fallback.efi"
fallback_options="-S autodetect --cmdline /etc/kernel/cmdline_fallback"
```

---

## 20. Build the UKI

```bash
mkdir -p /efi/EFI/Linux
mkinitcpio -P
```

---

## 21. Register EFI Boot Entries

```bash
efibootmgr --create --disk /dev/nvme0n1 --part 1 --label "Miraigadget-cachyos" --loader 'EFI\Linux\arch-linux-cachyos.efi' --unicode
efibootmgr --create --disk /dev/nvme0n1 --part 1 --label "Miraigadget-cachyos-fallback" --loader 'EFI\Linux\arch-linux-cachyos-fallback.efi' --unicode
efibootmgr --bootorder 0000,0001 --unicode
```

> **Note:** If the boot numbers assigned by `efibootmgr` differ from `0000`/`0001`, run `efibootmgr -v` to check and adjust the `--bootorder` command accordingly.

---

## 22. Set Root Password

```bash
passwd
```

---

## 23. Create User

Install the fish config package first:

```bash
pacman -Sy cachyos-fish-config
```

Create the user and set their password:

```bash
useradd -m -G wheel,audio,video,network,storage,optical,users -s /bin/fish lemon
passwd lemon
```

---

## 24. Configure sudo

```bash
EDITOR=vim visudo
```

Uncomment:

```
%wheel ALL=(ALL:ALL) ALL
```

And add the following line in the `Defaults` section:

```
Defaults insults
```

Save and exit.

---

## 25. System Timers & Time Sync

```bash
systemctl enable systemd-timesyncd.service
pacman -Sy pacman-contrib
systemctl enable paccache.timer fstrim.timer
```

---

## 26. makepkg Optimization

```bash
vim /etc/makepkg.conf
```

Find the `CFLAGS` and `CXXFLAGS` lines and change `-O3` to `-O2` in both.

Then add this line near the other `*FLAGS` entries:

```
RUSTFLAGS="-C opt-level=2 -C target-cpu=native"
```

---

## 27. Firewall

```bash
pacman -Sy firewalld
systemctl enable firewalld
```

---

## 28. Exit & Reboot

```bash
exit
umount -R /mnt
reboot
```

---

Done. The system boots directly via the UKI entries registered in step 21 — `Miraigadget-cachyos` as default, `Miraigadget-cachyos-fallback` as backup.
