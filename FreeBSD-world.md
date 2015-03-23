# Preparation

 1. Check make.conf and src.conf before compiling.
 1. Create a custom kernel configuration file.

# Compiling

 2. `make buildworld`
 2. `make kernel KERNCONF=FOO INSTKERNNAME=kernel.new`

    The new kernel will be installed in `/boot/kernel.new`.

 2. `nextboot -o '-s' -k kernel.new`

    The following `/boot/nextboot.conf` will be created:

        nextboot_enable="YES"
        kernel="kernel.new"
        kernel_options="-s"

 2. `reboot`

    Reboot into single-user mode.

# In Single-User Mode

 3. `mount -uw /`
 3. `mount -a`
 3. `zfs mount -a` (if using ZFS)
 3. `swapon -a` (if using swap)
 3. `adjkerntz -i`
 3. `etcupdate -pF`
 3. `cd /usr/src`  
    `make installworld`
 3. `etcupdate -F`

    Or `etcupdate extract` if running for the first time.

 3. `make check-old`  
    `make delete-old`  
    `make delete-old-libs`

    Or `yes | make delete-old` to delete without confirmation.

 3. ``for i in `seq 0 N`; do gpart bootcode -b /boot/pmbr -p /boot/gptboot -i 1 da$i; done``

    Or `-p /boot/gptzfsboot` if booting from ZFS. Replace `N` and `da$i` as necessary.

# Update Jails

 4. `ezjail-admin update -i`
 4. `for i in foo bar baz; do etcupdate -F -D /usr/jails/$i; done`
 4. `for i in foo bar baz; do yes | make delete-old DESTDIR=/usr/jails/$i; done`

# Final Steps

 5. Don't forget to move the new kernel into the right place!

    `cd /boot && mv kernel kernel.old && mv kernel.new kernel`

 5. `reboot`