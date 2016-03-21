**Lab6 Preview Report**
===================


**Topics**
------------

 - Root file system build tools (do not limited to Linux or Yocto)

**Root file system build tools (do not limited to Linux or Yocto)**
-------------
- **Introduction**  
Root file system is quite important in operating system. Without it, we can not don anything. However in embedding system, the file system need to be simplified to run so we need some tools to help us build up root file system. Following are some useful tools:

  1.**Yocto Project** is an open source collaboration project that provides templates, tools and methods to help you create custom Linux-based systems for embedded products regardless of the hardware architecture. It's a complete embedded Linux development environment with tools, metadata, and documentation. The free tools are easy to get started with, powerful to work with (including emulation environments, debuggers, an Application Toolkit Generator, etc.) and they allow projects to be carried forward over time without causing you to lose optimizations and investments made during the project’s prototype phase.

  2.**Buildroot** is a tool that simplifies and automates the process of building a complete Linux system for an embedded system, using cross-compilation. Buildroot can be used for any combination of these options, independently. It also supports numerous processors and their variants, which is quite useful for embedding system.

  3.**OpenWRT** provides a fully writable filesystem with package management. This frees you from the application selection and configuration provided by the vendor and allows you to customize the device through the use of packages to suit any application.


- **Related parts of our lab**   
In this lab, we will use Yocto to build our file system. First we need to prepare some package to generate image. Then we use **bitbake** to build the generated image. Then we will get Yocto-built images. After we transmit kernel and dtb to the board through TFTP and move the rootfs we built to $PRJROOT/rootfs-yocto/ (require sf), using ssh to login nitrogen6x. Finally we can use some Yocto's functions.

- **Questions about the topic or our lab**   
Nothing speicial.