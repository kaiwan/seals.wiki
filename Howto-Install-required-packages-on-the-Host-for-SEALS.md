Setting up your system to try out the SEALS project (in a nutshell, allowing one to build a “skeletal” ARM/Linux kernel and root filesystem emulated using Qemu):

## **Required Components:**
* x86-to-ARM toolchain
* If x86_64 host, you will require to install support for 32-bit libraries on the host
* Kernel configuration menu : libncurses5-dev
* Busybox (see http://busybox.net )
* mkfs.ext4
* Qemu for ARM


## Details

In general, it's a good idea to first determine of your network requires to go through a proxy to access the distro's software repositories.
Also do a 
`sudo apt-get update`
first.

### x86-to-ARM GNU Toolchain

Download a toolchain here:
http://sourcery.mentor.com/public/gnu_toolchain/arm-none-linux-gnueabi/ 

Eg. link to direct download:
http://sourcery.mentor.com/public/gnu_toolchain/arm-none-linux-gnueabi/arm-2014.05-29-arm-none-linux-gnueabi.bin 

Then run the above .bin file as a shell script – it will self-extract and perform a wizard-based installation of the toolchain onto your host).

**IMPORTANT**: If on an x86_64 host (the usual case nowadays), you will require to install support for 32-bit libraries on the host:
Go to https://sourcery.mentor.com/GNUToolchain/kbentry62 and follow instructions there (based on your Linux distro and version).

For folks running the host on Debian or Ubuntu Linux 12.04 or later, the Short Answer to install all required 32-bit libraries is to run:
`sudo apt-get install libgtk2.0-0:i386 libxtst6:i386 gtk2-engines-murrine:i386 lib32stdc++6 libxt6:i386 libdbus-glib-1-2:i386 libasound2:i386 `

### Kernel configuration menu : 
Support to display the curses-based menu used in 'make menuconfig' requires the installation of certain headers:
`sudo apt-get install libncurses5-dev`

Qemu for ARM
	`sudo apt-get install qemu-system-arm`

