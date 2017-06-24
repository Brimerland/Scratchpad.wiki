After reinstalling Windows the GRUB bootmanager is deleted.
Also you might have killed and regenerated the EFI partition.

To repair this boot a live cd and do this...
(sdLINUX is your linux partition including the /boot folder.

    sudo mount /dev/sdLINUX /mnt 
    (sudo mount /dev/sdBOOT /mnt/boot) // only needed when having a separate boot partition 
    sudo mount /dev/sdEFI /mnt/boot/efi
    
    sudo mount -o bind /dev /mnt/dev
    sudo mount -o bind /sys /mnt/sys
    sudo mount -t proc /proc /mnt/proc
    sudo cp /proc/mounts /mnt/etc/mtab
    
    sudo chroot /mnt /bin/bash 

Make sure the UUIDs in /etc/fstab are correct. Use blkid to verify.

    grub-install
    update-grub

Done. Exit. Reboot!

