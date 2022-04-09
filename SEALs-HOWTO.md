# SEALs - "Simple Embedded Arm Linux system" 
Custom kernel + DTB + root filesystem images for an "embedded" QEMU/ARM-32 Linux system.

How to use this project:
**Familiarize yourself** with the embedded Linux build environment, 
prerequisites (GNU toolchain), etc. (read through the links provided below).  
(And do glance through the ['Home' wiki page](https://github.com/kaiwan/seals/wiki) first).

---------------------------------------------------------------
Steps:
---------------------------------------------------------------

0. Prereqs: install the following packages:
`sudo apt install qemu-system-arm lzop libncurses5-dev libncursesw5 libncursesw5-dev mkfs.ext4 make`
In case you face issues installing the libncursesw package, do refer this link: https://askubuntu.com/a/1254311/245524.
 
1. Create a staging folder
`mkdir -p ~/seals_staging/seals_staging_vexpress`
`STG=~/seals_staging/seals_staging_vexpress`

2. Install latest toolchain (as of Apr 2022):
`wget https://developer.arm.com/-/media/Files/downloads/gnu-a/10.3-2021.07/binrel/gcc-arm-10.3-2021.07-x86_64-arm-none-linux-gnueabihf.tar.xz` 
Extract to /opt:
`sudo tar xf gcc-arm-10.3-2021.07-x86_64-arm-none-linux-gnueabihf.tar.xz --directory=/opt/`

3. change the PATH env variable to point to the toolchain bin/ folder
`export PATH=${PATH}:/opt/gcc-arm-10.3-2021.07-x86_64-arm-none-linux-gnueabihf/bin/`

4. Install kernel source tree in the staging dir

`cd $STG`
`wget https://mirrors.edge.kernel.org/pub/linux/kernel/v5.x/linux-5.10.109.tar.xz`
`tar xf linux-5.10.109.tar.xz`

5. Install busybox source tree in the staging dir

`cd $STG`
`wget https://busybox.net/downloads/busybox-1.33.2.tar.bz2`
`unzip busybox-1.33.2.tar.bz2`


**6. The build configuration script**  
Name: build.config 
Update it's content to reflect the staging dir, Linux kernel, busybox versions, locations on disk
where you've installed them, etc.

build.config is a soft (symbolic) link to the actual config file (by default it's set to
point to the build.config.vexpress config file). Update it to point to your required config file,
if different (f.e. if your new config file is named build.config.myboard, can use
  `ln -sf build.config.myboard build.config`
)

To help the developer configure the project environment, the build scripts
parse in and use a configuration script. This lets you (the developer/user) easily
change things like the paths to the toolchain, busybox source, images folder, etc.
Also, the ARM ISA to build against (choice currently is the ARMv7), the 
Linux kernel + busybox source tree location, etc.  

**7. The SEALs - "Simple Embedded Arm Linux system" - build script:**
Run it!

build_SEALS.sh  : the SEALS main build script.
 ARMv7 ARM Linux kernel, enhanced root filesystem: dynamic busybox, shared 
 libraries, init & etc files/scripts, device nodes, etc.
 We now use an ext4 filesystem, formatted upon a *non-volatile SDcard* as 
 the root filesystem!


**Resources / Links**  
Please refer these links for detailed info; in fact, the scripts were developed
using these resources extensively! 

Kernel / embedded :   
  ["Compile Linux kernel 3.2 for ARM and emulate with QEMU" by Balau](https://balau82.wordpress.com/2012/03/31/compile-linux-kernel-3-2-for-arm-and-emulate-with-qemu/)  
  ["Busybox for ARM on QEMU" by Balau](https://balau82.wordpress.com/2010/03/27/busybox-for-arm-on-qemu/)  
 
Many thanks to Balau for the knowledge and inspiration! :)  


-Kaiwan N Billimoria  
Em: kaiwan-dot-billimoria-at-gmail-dot-com  
Web: [kaiwantech.wordpress.com](http://kaiwantech.wordpress.com)  

