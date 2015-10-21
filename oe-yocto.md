[Source](http://web.archive.org/web/20130611231207/http://kexecboot.org/documentation/crosscompiling/oe-yocto "Permalink to linux-yocto-tiny as base for the creation of a kernel with embedded initramfs-kexecboot") # linux-yocto-tiny as base for the creation of a kernel with embedded initramfs-kexecboot In [OpenEmbedded][1] we used linux-yocto-tiny from the [ oe-core layer][2] as base for the creation of a kernel with embedded initramfs in the [ meta-initramfs layer.][3] The recipes hosted there are paired by the .bbappends in the [ meta-handheld BSP layer][4] (see [ kexecboot-klibc_git.bb][5] and [ kexecboot-klibc_git.bbappend][6]). PREMISES In kernel.bbclass there is logic allowing to embed an image as initramfs during the build of a kernel. CASE OF STUDY We want to deploy an upgrade kit composed by a binary installer/flasher and a zImage kernel+initramfs for .

NEEDED FILES  
In the minimalistic case we need just to add our BSP layer providing the configuration files for .

1) conf/.conf - the machine-specific configuration, setting:  
INITRAMFS_FSTYPES ?= "cpio.gz"  
KERNEL_IMAGETYPE ?= "zImage"

2) my-initramfs-image.bb - the recipe for the image which will be the cpio containing:  
IMAGE_FSTYPES = "${INITRAMFS_FSTYPES}"  
IMAGE_INSTALL = "my-list-of-packages"  

3) linux-my-initramfs.bb - the recipe for the kernel will contain the line:  
INITRAMFS_IMAGE = "my-initramfs-image"

We just want to deploy the kernel and don't need a package, so we set:  
PACKAGES = ""

Being based on a linux-yocto recipe this one would be provider of virtual/kernel as well.  
Thus to avoid "ERROR: Multiple .bb files are due to be built which each provide virtual/kernel" we set:  
PROVIDES = ""

Finally we rename our kernel:  
KERNEL_IMAGE_BASE_NAME = "${KERNEL_IMAGETYPE}-my-initramfs-${PV}-${PR}-${MACHINE}"  
KERNEL_IMAGE_SYMLINK_NAME = "${KERNEL_IMAGETYPE}-my-initramfs-${MACHINE}"

4) my-flasher.bb - the recipe providing the binary flasher

5) my-installer.bb - the recipe combining all parts of the puzzle, setting:  
DEPENDS = "my-flasher linux-my-initramfs"

SEE FOR EXAMPLE THE CORRESPONDING FILES:  
1) [ zaurus.inc][7] as included by all Zaurus machine configuration files  
2) [ initramfs-kexecboot-klibc-image.bb][8]  
3) [ linux-yocto-tiny-kexecboot_3.8.bb][9] and [ linux-yocto-tiny-kexecboot_3.8.bbappend][10]  
4)[ zaurus-updater][11]  
5) [ zaurus-installer][12]

[1]: /web/20130611231207/http://www.openembedded.org/wiki/OpenEmbedded-Core
[2]: /web/20130611231207/http://cgit.openembedded.org/openembedded-core
[3]: /web/20130611231207/http://cgit.openembedded.org/meta-openembedded/tree/meta-initramfs
[4]: /web/20130611231207/http://cgit.openembedded.org/meta-handheld
[5]: /web/20130611231207/http://cgit.openembedded.org/meta-openembedded/tree/meta-initramfs/recipes-bsp/kexecboot/kexecboot-klibc_git.bb
[6]: /web/20130611231207/http://cgit.openembedded.org/meta-handheld/tree/recipes-bsp/kexecboot/kexecboot-klibc_git.bbappend
[7]: /web/20130611231207/http://cgit.openembedded.org/meta-handheld/tree/conf/machine/include/zaurus.inc
[8]: /web/20130611231207/http://cgit.openembedded.org/meta-openembedded/tree/meta-initramfs/recipes-bsp/images/initramfs-kexecboot-klibc-image.bb
[9]: /web/20130611231207/http://cgit.openembedded.org/meta-openembedded/tree/meta-initramfs/recipes-kernel/linux/linux-yocto-tiny-kexecboot_3.8.bb
[10]: /web/20130611231207/http://cgit.openembedded.org/meta-handheld/tree/recipes-kernel/linux/linux-yocto-tiny-kexecboot_3.8.bbappend
[11]: /web/20130611231207/http://cgit.openembedded.org/meta-handheld/tree/recipes-bsp/zaurus-utils/zaurus-updater.bb
[12]: /web/20130611231207/http://cgit.openembedded.org/meta-handheld/tree/recipes-bsp/zaurus-utils/zaurus-installer.bb
  