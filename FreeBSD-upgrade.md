# Create boot environment

```shell
bectl create $VERSION
bectl mount $VERSION /mnt
mount -t nullfs /usr/local /mnt/usr/local
# mount other dirs as needed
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
```

# Activate boot environment

```
# unmount dirs as needed
bectl umount $VERSION
bectl activate $VERSION
reboot
```