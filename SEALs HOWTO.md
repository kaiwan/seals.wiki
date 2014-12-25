SEALs - "Simple Embedded Arm Linux system" 
Custom kernel + root filesystem for an "embedded" QEMU/ARM-32 Linux system.

How to use this project:
---------------------------------------------------------------
Steps:
---------------------------------------------------------------
1. **Familiarize yourself** with the embedded Linux build environment, 
prerequisites (GNU toolchain), etc. (read through the links provided below).  

2. **Install all required components** before starting to use these scripts:
 - x86-to-ARM toolchain (pl see download links below)
_   (remember to change the PATH env variable to point to the toolchain bin/ folder)_
 - busybox middleware component
 - QEMU (particularly, qemu-system-arm)
 - mkfs.ext4
 - libncurses5-dev package
 - make (binutils)  

You can use your distro's package manager software to install all packages
(typically apt-get / dpkg on Debian/Ubuntu/Mint or yum on Fedora).  


**3. The SEALs - "Simple Embedded Arm Linux system" - build scripts:**

1_build_QEMU_ARM_initrd.sh  :  very simplistic build script.
 Builds only a ARM Linux kernel, simple initrd-based root filesystem: static 
 busybox, no shared libraries.

2_build_QEMU_ARM_sdcard.sh  : much enhanced version of above 1_build_QEMU_ARM.sh
 ARMv7 ARM Linux kernel, enhanced root filesystem: dynamic busybox, shared 
 libraries, init & etc files/scripts, device nodes, etc.
 We now use an ext4 filesystem, formatted upon a *non-volatile SDcard* as 
 the root filesystem!
** *Use this script by default***

3_build_QEMU_ARM_initrd.sh  : in addition to what 2build does, also:
 Populates the root filesystem with a fully built 'valgrind' for ARMv7.
 This increases space usage by the initrd image by ~85 MB!
_Note that valgrind will only work when you use the ARM v7 cpu variant_.  

**!NOTE!** 
The 2_build_QEMU_ARM_sdcard.sh is the recommended one to use. The other two are not under active development and have been minimally tested.  


**4. The build configuration script**  
Name: build.config 

To help the developer configure the project environment, the build scripts
parse in and use a configuration script. This lets you (the developer/user) easily
change things like the paths to the toolchain, busybox source, images folder, etc.
Also, the ARM ISA to build against (choice is currently between the ARMv5 and ARMv7), the 
Linux kernel source tree location, etc.  

Please read through and edit as required, the config file. 

The beginning part: 
This is the configuration file; all config variables must go here.  
!! IMP NOTE TO THE END-USER OF THIS PROJECT !!  
You are responsible for editing this configuration file, setting the 
variables to sane values.
To help you out, the place in the source below which has the config  
variables that you MUST update have been marked with a comment line 
as follows:  
@@@@@  
So, you could just search for this string '@@@@@' (excluding the quotes of course),  
and make sure you update the following config variable(s) to the sane value  
for your box.   



**Resources / Links**  
Please refer these links for detailed info; in fact, the scripts were developed
using these resources extensively! 

Kernel / embedded :   
  ["Compile Linux kernel 3.2 for ARM and emulate with QEMU" by Balau](https://balau82.wordpress.com/2012/03/31/compile-linux-kernel-3-2-for-arm-and-emulate-with-qemu/)  
  ["Busybox for ARM on QEMU" by Balau](https://balau82.wordpress.com/2010/03/27/busybox-for-arm-on-qemu/)  
 
Many thanks to Balau for the knowledge and inspiration! :)  

x86-to-ARM Toolchain download:  
http://sourcery.mentor.com/public/gnu_toolchain/arm-none-linux-gnueabi/  
Eg. link to direct download:  
http://sourcery.mentor.com/public/gnu_toolchain/arm-none-linux-gnueabi/arm-2014.05-29-arm-none-linux-gnueabi.bin  


-Kaiwan N Billimoria  
Em: kaiwan-at-kaiwantech-dot-com  
Web: [kaiwantech.in](http://kaiwantech.in)  

