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

GPIO, stands for General-purpose input/output, is a generic pin on an integrated circuit whose behavior—including whether it is an input or output pin—is controllable by the user at run time. GPIO pins have no predefined purpose, and go unused by default. The idea is that sometimes a system integrator who is building a full system might need a handful of additional digital control lines—and having these available from a chip avoids having to arrange additional circuitry to provide them. 

I2C (Inter-Integrated Circuit), pronounced I-squared-C, is a multi-master, multi-slave, single-ended, serial computer bus invented by Philips Semiconductor (now NXP Semiconductors). It is typically used for attaching lower-speed peripheral ICs to processors and microcontrollers in short-distance, intra-board communication.

- **Related parts of our lab**   

We can use GPIO and I2C to embedded applications (Arduino, BeagleBone, PSoC kits, Raspberry Pi, etc.). Use GPIO for reading from various environmental sensors (IR, video, temperature, 3-axis orientation, and acceleration), and for writing output to DC motors (via PWM), audio, LCD displays, or LEDs for status. Use I2C to attach lower-speed peripheral ICs to broad.

- **Questions about the topic or our lab**   
Nothing speicial.