**Lab2 Preview Report**
===================


**Topics**
------------

 - Install and start kermit for serial terminal
 - Install/Update U-boot to Nitrogen6X
 - Setup TFTP Server and Setup U-boot internet configuration
 - Install kernel and rootfs to SD card
 - Login and configure network for Nitrogen6X

**Install and start kermit for serial terminal**
-------------
- **Introduction**        
    Kermit is a communications software for serial and network connections. It can be easily used by change it's initialization file, .kermrc.
- **Related parts of our lab**        
    Make sure to change its initialization file, .kermrc, in home directory before we start kermit. After changing it, we can use `$ sudo kermit -c` to start kermit.

**Install/Update U-boot to Nitrogen6X**
-------------
- **Introduction**        
    A boot loader is a software that executes soon after powering up a computer. In an embedded system, we don't have a bios to perform the initial system configuration. So we need **U-boot** to take care of the low-level board initializations. U-boot is the standard boot loader used in ARM boards, which provides out-of-the-box support for hundreds of embedded boards.

- **Related parts of our lab**        
    Before install U-boot on the board’s Flash memory, we should do the following two steps.
    1. Prepare new U-boot and scripts in micro SD (u-boot.nitrogen6q, 6x_upgrade) 
    2. Test USB OTG port and connection (adjust SW2)
  
    Then, Connect board with a serial terminal, starting **imx_usb** and run a temporary U-boot. We need to terminal screen here, `T-host` and `T-kermit`. Before install U-boot on board’s NAND flash, we need to erase it first then install and update the new U-boot. Disconnect the USB OTG (switch SW2 off) and test the new U-boot.

**Setup TFTP Server and Setup U-boot internet configuration**
-------------
- **Introduction**           
    TFTP stands for Trivial File Transfer Protocol, a simple file transfer protocol which allows a client to get from or put a file onto a remote host.
- **Related parts of our lab**        
    Install TFTP server first and download kernel and rootfs(uImage, uImage.dtb, uramdisk.img) Then set U-boot environment for internet access. Do not forget to modify host's IP in setting steps.

**Install kernel and rootfs to SD card**
-------------
- **Introduction**    
    We use **SD card** as a medium to transfer **kernel** and  **rootfs** to board.      
- **Related parts of our lab**        
    We need to unmounts and delete all partition first, creating partitions and put kernel and rootfs into SD card. Then we take out the SD card and plug into the board. Seeing a login prompt `nitrogen6x login :` means you success.

**Login and configure network for Nitrogen6X**
-------------
- **Introduction**    
    Login with root and check the network IP of the board.      
- **Related parts of our lab**        
    `ifconfig` can be used to check the network informations.   
    We can even telnet PTT after this step!