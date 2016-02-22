**Lab2 Preview Report**
===================


**Topics**
------------

 - Booting process of an embedded system board
 - OS kernel and file system

**Booting process of an embedded system board**
-------------
- **Introduction**  

- **Related parts of our lab**        



**OS kernel and file system**
-------------
- **Introduction**    
    The **kernel** is the essential center of a computer operating system, the core that provides basic services for all other parts of the operating system.  
    **Rootfs** stands for Root Fils System, which contains very critical files and a small, infrequently modified filesystem has a better chance of not getting corrupted.
        
- **Related parts of our lab**        
    The first method will download kernel and ramdisk rootfs with **tftp** from the host and boot into the kernel.       
    The second method retrieve a kernel from **micro SD card** and boot with a filesystem also in micro SD.

**Introduce kermit**
-------------
- **Introduction**        
    Kermit is a communications software for serial and network connections. It can be easily used by change it's initialization file, .kermrc.
- **Related parts of our lab**        
    Make sure to change its initialization file, .kermrc, in home directory before we start kermit. After changing it, we can use `$ sudo kermit -c` to start kermit.

**Introduce U-boot**
-------------
- **Introduction**        
    A boot loader is a software that executes soon after powering up a computer. In an embedded system, we don't have a bios to perform the initial system configuration. So we need **U-boot** to take care of the low-level board initializations. U-boot is the standard boot loader used in ARM boards, which provides out-of-the-box support for hundreds of embedded boards.

- **Related parts of our lab**        
    In this lab, we install U-boot on the board’s Flash memory. Before installing, we should do the following two steps.
    1. Prepare new U-boot and scripts in micro SD (u-boot.nitrogen6q, 6x_upgrade) 
    2. Test USB OTG port and connection (adjust SW2)
  
    Then, Connect board with a serial terminal, starting **imx_usb** and run a temporary U-boot. 

**Introduce TFTP Server**
-------------
- **Introduction**           
    TFTP stands for Trivial File Transfer Protocol, a simple file transfer protocol which allows a client to get from or put a file onto a remote host.
- **Related parts of our lab**        
     we install a tftp server on the Ubuntu host, serving kernel and Ramdisk rootfs files on the tftp server. In the first method, we download kernel and rootfs(uImage, uImage.dtb, uramdisk.img) with tftp, setting U-boot environment for internet access. 