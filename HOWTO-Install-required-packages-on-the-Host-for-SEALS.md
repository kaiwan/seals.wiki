Setting up your system to try out the SEALS project (in a nutshell, allowing one to build a “skeletal” ARM/Linux kernel and root filesystem emulated using Qemu):

## **Required Components:**
* x86-to-ARM Linaro toolchain
* Kernel configuration menu : libncurses5-dev
* Busybox (see http://busybox.net )
* mkfs.ext4
* Qemu for ARM

### Optional : strace
Having the versatile 'strace' on-board is always helpful!
Finally, have found a website that describes how to successfully cross-compile this elusive
little utility for ARM! Here it is:
[Cross compiling for ARM with Ubuntu 16.04 LTS](http://jensd.be/800/linux/cross-compiling-for-arm-with-ubuntu-16-04-lts)

Have used it on Fedora 28 with the Linaro toolchain (see below) and all went well.
***

## Details

### x86-to-ARM GNU Toolchain

_**[UPDATE: 23Mar2018: the download links provided earlier) for the Mentor Graphics toolchain do not work any longer.**_
_**Thus, we show how to install the toolchain ]**_.

NOTE- often, folks install a toolchain using the distro's package management software
(like apt, dnf or yum). Well, that does install a basic toolchain but I find that it's
incomplete in an important aspect: the toolchain 'sysroot' libraries, sbin and usr components!

For this reason, I strongly suggest you don't take the shortcut and just install a toolchain
via the package manager; rather, follow the steps below to properly install the **Linaro 
x86-to-ARM GNU EABI5 toolchain on Linux**:

_The links provided below are representative; they're fine as of this writing (Nov 2018) but
may change in future._

[Linaro Releases - ARM Toolchain download link page.](https://releases.linaro.org/components/toolchain/binaries/)

Navigate to the above URL and download the latest stable version of gcc-linaro-x.y.z-[...] and sysroot-glibc-linaro-<ver...>

(As of this writing, here are the download links:
- Toolchain\: GCC ver 7.3.1 \:  https://releases.linaro.org/components/toolchain/binaries/latest-7/arm-linux-gnueabihf/gcc-linaro-7.3.1-2018.05-x86_64_arm-linux-gnueabihf.tar.xz
- Sysroot\: https://releases.linaro.org/components/toolchain/binaries/latest-7/arm-linux-gnueabihf/sysroot-glibc-linaro-2.25-2018.05-arm-linux-gnueabihf.tar.xz

FYI, the 'sysroot' zip file contains the content on the target of the following directories:
 /etc  /lib  /sbin  /usr  /var
This content is very important and required on the target root filesystem (the SEALS script will detect it's presence and copy across all the data to the target rootfs).
).

_**Steps after downloading:**_
1. Extract the above .tar.xz files (I extracted them into my ~/Downloads dir)
2. Set, in the _build.config_ file:

   2.1 the `CXX` variable to the toolchain prefix (usually `arm-linux-gnueabihf-` )

   2.2 the `CXX_LOC` variable  to the download location on your disk.


[Good resources on Toolchains: 
 [https://elinux.org/Toolchains](https://elinux.org/Toolchains)

 [https://toolchains.bootlin.com/](https://toolchains.bootlin.com/) ].

***

For the installs performed below, and in general, it's a good idea to first determine
if your network requires to go through a proxy to access the distro's software repositories.
Also do a 
`sudo apt-get update`
first.

### Kernel configuration menu : 
### NOTE  Specifying an incorrect kernel configuration often results in the kernel (qemu) hanging very early
at boot. So getting the kernel config right is critical. Hence, to help the user, we provide a working sample
kernel config file (for kernel ver 4.14.52) here: `doc/kconfig_4.14.52`. One could use this as a base.

Support to display the curses-based menu used in 'make menuconfig' requires the installation of certain headers:

`sudo apt-get install libncurses5-dev`

**Qemu for ARM**

`sudo apt-get install qemu-system-arm`
