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

_**[UPDATE: 23Mar2018: the download links provided earlier) for the Mentor Graphics toolchain do not work any longer.**_
_**Thus, we show how to install the toolchain package(s)]**_.

On Ubuntu:

`sudo apt install gcc-arm-linux-gnueabi binutils-arm-linux-gnueabi`

On Fedora, install it with:

`sudo dnf install arm-none-eabi-binutils-cs-1\:2.28-3.fc27.x86_64 arm-none-eabi-gcc-cs-1\:7.1.0-5.fc27.x86_64`

The above example was for Fedora 27 particularly; in general, the syntax is:

`sudo dnf install arm-none-eabi-binutils-cs-<version#> arm-none-eabi-gcc-cs-<version-#>`

Tip: Fedora case above: to get the version number, type the above command and after typing `arm-none-eabi-binutils-` press the [Tab] key twice; it will auto-complete providing a list of choices; choose the latest version and press [Enter].

In general, a good resource on Toolchains: [https://elinux.org/Toolchains](https://elinux.org/Toolchains) .

### Kernel configuration menu : 
Support to display the curses-based menu used in 'make menuconfig' requires the installation of certain headers:
`sudo apt-get install libncurses5-dev`

Qemu for ARM
	`sudo apt-get install qemu-system-arm`

