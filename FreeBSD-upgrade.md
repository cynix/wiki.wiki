# Ensure packages are up to date

```shell
pkg upgrade -r FreeBSD-ports
```

# Create boot environment

```shell
bectl create $VERSION
bectl mount $VERSION /mnt
mount -t nullfs /var/cache/pkg /mnt/var/cache/pkg
```

# Upgrade system

```shell
pkg -o ABI=FreeBSD:15:$(uname -p) -o OSVERSION=1501000 --rootdir /mnt upgrade -r FreeBSD-base
```

https://www.freebsd.org/releases/15.1R/upgrading/

# Update bootloader

## Automatic

```shell
pkg install loaders-update
```

https://github.com/emrion/uploaders/

## Manual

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
umount /mnt/var/cache/pkg
bectl umount $VERSION
bectl activate $VERSION
reboot
```