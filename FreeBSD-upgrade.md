# Ensure packages are up to date

```shell
pkg upgrade -r FreeBSD
```

# Create boot environment

```shell
bectl create $VERSION
bectl mount $VERSION /mnt
mount -t nullfs /var/cache/pkg /mnt/var/cache/pkg
```

# Upgrade system

## freebsd-update

```shell
freebsd-update -b /mnt -d /mnt/var/db/freebsd-update -r "$VERSION"-RELEASE upgrade
freebsd-update -b /mnt -d /mnt/var/db/freebsd-update install
freebsd-update -b /mnt -d /mnt/var/db/freebsd-update install
freebsd-update -b /mnt -d /mnt/var/db/freebsd-update install
```

## pkgbase

```shell
pkg --rootdir /mnt upgrade
```

# Update bootloader

BIOS:

```
gpart bootcode -b /mnt/boot/pmbr -p /mnt/boot/gptzfsboot -i 1 $PROVIDER
```

UEFI:

```
cp /mnt/boot/loader.efi /boot/efi/EFI/Boot/BootX64.efi # or BootAA64.efi
cp /mnt/boot/loader.help.efi /boot/efi/EFI/Boot/loader.help.efi
```

# Activate boot environment

```
umount /mnt/var/cache/pkg
bectl umount $VERSION
bectl activate $VERSION
reboot
```