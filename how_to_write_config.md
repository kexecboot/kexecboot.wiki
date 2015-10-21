# How to write config file
Submitted by Jay7 on Wed, 04/20/2011 - 11:53

Kexecboot is looking into targets media /boot directory for boot.cfg file (/boot/boot.cfg). If found it will be loaded and parsed.

File boot.cfg is plain text file. Lines starting from '#' are comments. Options have form of 'KEY=value'.


Starting from [revision dea41945ac][1] config file may have multiple section. Sections are separated by KERNEL parameter.

KERNEL is only really required paramter. (NOTE: this may be changed soon in favour of LABEL).

All possible options are described in table below.
| ----- | | Option | Decription | | KERNEL | Full path to kernel (required) | | LABEL | Show this label in kexecboot menu | | APPEND | Append value to kexec'ed kernel cmdline | | INITRD | Full path to initrd file | | ICON | Full path to icon (in XPM format currently) to be shown in kexecboot menu | | PRIORITY | Priority of item in kexecboot menu. Items with highest priority will be shown at top of menu. Default is 0 (lowest, ordered according to /proc/partitions content) |


## Sample boot.cfg
\# kexecboot configuration file
\# Default kernel
KERNEL=/boot/zImage
LABEL=Default working kernel
APPEND=quiet splash
ICON=/boot/default.xpm
PRIORITY=100

\# Testing kernel
KERNEL=/boot/zImage-testing
LABEL=Testing kernel
APPEND=logo.nologo debug
ICON=/boot/testing.xpm
PRIORITY=50

\# Other
KERNEL=/boot/zImage-tmp

[1]: /web/20120617160838/https://github.com/kexecboot/kexecboot/commit/dea41945ac892832008ac28c8111826f16d5412e
  