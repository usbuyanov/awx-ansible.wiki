You will need to interrupt your boot loader and edit the default boot loader entry to append console=tty1 rd.break at the end of the linux16 line (hit <ctrl+x> to boot with modified config).
You should be getting the switch_root prompt and your /sysroot filesystem should be mounted ro, which you’ll have to remount rw:
# mount -o remount,rw /sysroot
# chroot /sysroot
chroot /sysroot
After you chroot it, you can change the password.  If you’re running SELinux, you’ll have to force it to relabel the filesystem with the proper context or the new /etc/shadow file won’t be able to be read:
# touch /.autorelabel
Exit (twice) to continue with the boot process and you should be able to login with you newly recovered root password