# Ensure packages are up to date

```shell
pkg upgrade -r FreeBSD-ports
```

Install loaders-update if not already installed:

```shell
pkg install loaders-update
```

# Create boot environment

```shell
bectl create $VERSION
bectl mount $VERSION /mnt
```

If you have custom pkg repo configs:

```shell
mount -t nullfs -o ro /usr/local /mnt/usr/local
```

Share pkg cache with host:

```shell
mount -t nullfs /var/cache/pkg /mnt/var/cache/pkg
```

# Upgrade system

Optionally verify pkg config:

```shell
pkg-static -o ABI=FreeBSD:15:$(uname -p) -o OSVERSION=1502000 --chroot /mnt -vv
```

Upgrade base:

```shell
pkg-static -o ABI=FreeBSD:15:$(uname -p) -o OSVERSION=1502000 --chroot /mnt upgrade -r FreeBSD-base
```

Optionally check package integrity:

```shell
pkg-static --chroot /mnt check -ands
```

https://www.freebsd.org/releases/15.2R/upgrading/

# Update bootloader

## Automatic

Avoid clobbering /mnt:

```shell
mkdir /tmp/esp
```

Update bootloader (with confirmation):

```shell
loaders-update shoot-me -s /mnt/boot -m /tmp/esp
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

```shell
umount /mnt/usr/local /mnt/var/cache/pkg
```

```shell
bectl umount $VERSION
bectl activate $VERSION
shutdown -r now
```