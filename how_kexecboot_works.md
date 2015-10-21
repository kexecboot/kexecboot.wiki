# How kexecboot works
Submitted by Jay7 on Wed, 04/20/2011 - 11:55
 * Devices bootloader is loading and starting kexecboot kernel
 * Kernel is starting kexecboot binary as init process from initramfs
 * Kexecboot then does following:
1. enumerate /proc/partitions entries (except partitions smaller than 200Kb);
2. if devices-recreating feature is enabled then remove device node from /dev and mknod' it again;
  3. check every partitions for known (using fstype routine from klibc) and supported (using /proc/filesystems) filesystem;
  4. try to mount partitions and look for boot.cfg;
  5. if boot.cfg exists then read and parse it else check for default kernels (/boot/[zu]Image, /[zu]Image);
  6. sort items found by PRIORITY;
  7. show menu and wait for selection;
  8. run kexec binary to load and boot selected kernel;


 ## Notes
 1. There is 'undocumented' support for 'machine-kernel'. When enabled, kexecboot will look into /proc/cpuinfo for 'Hardware' line, lowercase it, replace spaces by '_', then prepend it with '/boot/zImage-' string. This path will be used to look for kernel as well when no boot.cfg is found. This 'feature' is obsoleted. If you are using this feature please let us know.
 2. Currently fstype routine can recognize following FS'es and devices content: gzip, cramfs, romfs, xfs, ext4, squashfs, ext3, ext2, minix, jffs2, vfat, nilfs2, ocfs2, reiserfs, reiser4, gfs2, jfs, iso9660, luks, lvm2, swap, suspend.
 3. uImage and zImage support is controlled by –with-zimage and –with-uimage configure options
 4. kexec binary should reside in /usr/sbin/kexec
 5. kexec will load kernel with following cmdline: 'root= rootfstype= rootwait mtdparts= fbcon= '  