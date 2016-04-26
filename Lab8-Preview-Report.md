**Lab8 Preview Report**
===================


**Topics**
------------

 - Linux device driver
 - GPIO and I2C

**Linux device driver**
-------------
- **Introduction**       

A driver is a program that lets the operating system communicate with specific computer hardware. Computer parts need a driver because they do not use standard commands. Different operating systems also need different drivers, a driver written for Linux can not be used by Microsoft Windows (there are some exceptions). A device driver is a computer program that operates or controls a particular type of device that is attached to a computer. A driver provides a software interface to hardware devices, enabling operating systems and other computer programs to access hardware functions without needing to know precise details of the hardware being used.

In Linux environments, programmers can build device drivers as parts of the kernel, separately as loadable modules, or as user-mode drivers. There are several different devices in Linux. When you write device drivers, it’s important to make the distinction between “user space” and “kernel space”. Here's a simple illustration about it.

![](http://www.embeddedlinux.org.cn/essentiallinuxdevicedrivers/final/images/ZTVyMWQ5OHB0Z2lzMC8vbWMzNWE5NC9yMzZnMjdhZ3AuaWNzaTAxLzJmNGhpZ2Y-.jpg)

- **Related parts of our lab**   

We will use scull driver(Simple Character Utility for Loading Localities) in this lab. We first install scull device driver by using “insmod” and use ```grep scull /proc/devices``` to show the major number of scull. Then we can use “mknod” to create a device node. In order to trace scull’s IO operations, we add printk() in specific function then compile again. Now we write an arbitrary string to the scull device and use dmesg to list the content of log. Then we will use scull to test driver on Nitrogen6X

- **Questions about the topic or our lab**   
Nothing speicial.

**GPIO and I2C**
-------------
- **Introduction**    



- **Related parts of our lab**   


- **Questions about the topic or our lab**   
Nothing speicial.