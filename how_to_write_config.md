# How to write config file

Kexecboot is looking into the targets media `/boot` directory for a `boot.cfg` file (`/boot/boot.cfg`). If found it will be loaded and parsed.

`boot.cfg` is a plain text file. Line starting from '#' is a comment. Option have a form of `KEY=value`.
A config file may have multiple sections separated by `LABEL` parameter.

The possible options are:

| Option | Description |
| ------ | ----------- |
| `LABEL` | Show this label in a kexecboot menu |
| `KERNEL` | Full path to the kernel |
| `APPEND` | Append value to the kexec'ed kernel cmdline |
| `INITRD` | Full path to the initrd file |
| `ICON` | Full path to the icon (in XPM format currently) to be shown in a kexecboot menu |
| `PRIORITY` | Priority of the item in a kexecboot menu. Items with highest priority will be shown at the top of the menu. Default is `0` (lowest, ordered according to /proc/partitions content) |

## Sample boot.cfg

```
# kexecboot configuration file   
# Default kernel  
LABEL=Default working kernel  
KERNEL=/boot/zImage  
APPEND=quiet splash  
ICON=/boot/default.xpm  
PRIORITY=100  

# Testing kernel  
LABEL=Testing kernel  
KERNEL=/boot/zImage-testing  
APPEND=logo.nologo debug  
#INITRD=/boot/initramfs.cpio.gz  
ICON=/boot/testing.xpm  
PRIORITY=50  

# Forced pivoting  
LABEL=oldkernel  
KERNEL=/boot/zImage-old  
APPEND=root=/dev/mtd2 rootfstype=jffs2  
```
