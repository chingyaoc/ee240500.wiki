**Lab2 Preview Report**
===================


**Topics**
------------

 - Install and start kermit for serial terminal
 - Install/Update U-boot to Nitrogen6X
 - Setup TFTP Server and Setup U-boot internet configuration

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


- **Related parts of our lab**

**Topic2**
-------------
- **Introduction**
- **Related parts of our lab**