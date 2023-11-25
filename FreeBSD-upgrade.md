# Upgrade system

```shell
export VERSION=14.0
bectl create $VERSION
bectl mount $VERSION /mnt
freebsd-update -b /mnt -d /mnt/var/db/freebsd-update -r "$VERSION"-RELEASE upgrade
freebsd-update -b /mnt -d /mnt/var/db/freebsd-update install
freebsd-update -b /mnt -d /mnt/var/db/freebsd-update install
freebsd-update -b /mnt -d /mnt/var/db/freebsd-update install
```

# Update bootloader

GPT:

```
gpart bootcode -b /mnt/boot/pmbr -p /mnt/boot/gptzfsboot -i 1 $PROVIDER
```

EFI:

```
cp /mnt/boot/loader.efi /boot/efi/EFI/Boot/BootX64.efi # or BootAA64.efi
```

# Activate boot environment

```
bectl umount $VERSION
bectl activate $VERSION
reboot
```