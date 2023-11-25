# Upgrading

```shell
bectl create 14.0
bectl mount 14.0 /mnt
freebsd-update -b /mnt -d /mnt/var/db/freebsd-update -r 14.0-RELEASE upgrade
freebsd-update -b /mnt -d /mnt/var/db/freebsd-update install
freebsd-update -b /mnt -d /mnt/var/db/freebsd-update install
freebsd-update -b /mnt -d /mnt/var/db/freebsd-update install
```