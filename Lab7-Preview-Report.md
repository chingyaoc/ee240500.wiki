**Lab7 Preview Report**
===================


**Topics**
------------

 - Source code debugger
 - System emulator

**Source code debugger**
-------------
- **Introduction**      
Debugging is one of the most annoy thing during coding. Actually, we may spend ten times time on debugging rather than coding. To debug efficiently, we need some tools to help us. So now we are going to introduce GDB, stands for GNU Debuger, which is a free debugging software under linux environment.      
So, what is GDB? It allows you to see what is going on inside another program while it executes or what another program was doing at the moment it crashed. GDB can do four main kinds of things to help you catch bugs in the act      
    1. Start your program, specifying anything that might affect its behavior.    
    2. Make your program stop on specified conditions.    
    3. Examine what has happened, when your program has stopped.    
    4. Change things in your program, so you can experiment with correcting the effects of one bug and go on to learn about another.     
           
    The program being debugged can be written in Ada, C, C++, Objective-C, Pascal (and many other languages). Those programs might be executing on the same machine as GDB (native) or on another machine (remote). GDB can run on most popular UNIX and Microsoft Windows variants.

- **Related parts of our lab**   
We will first install GDB on board's roots. We will try to use GDB to find the bugs in hello world.c. We will learn how to use gdb to speed up the process of debugging.


- **Questions about the topic or our lab**   
Nothing speicial.

**System emulator**
-------------
- **Introduction**    
An emulator is hardware or software that enables one computer system to behave like another computer system. An emulator typically enables the host system to run software or use peripheral devices designed for the guest system.   
In this lab we will use QEMU which is a free and open-source hosted hypervisor that performs hardware virtualization. It emulates CPUs through dynamic binary translation and provides a set of device models, enabling it to run a variety of unmodified guest operating systems.


- **Related parts of our lab**   
In this lab, we will run QEMU server in QEMU, simulating a virtual ARM processor and run helloworld.c to debug. We first cross-compile helloword.c to generate arm runnable program. We first put it in ```/var/lib/tftpboot```. Then type ```tftp -g -r hello_arm 192.168.1.2```, ```tftp -g -r helloworld.c 192.168.1.2``` and ```chmod +x hello_arm```. After these steps, we can start gdb server and let gdb connect to it. Finally, we can run GDB on ubuntu and connect to the gdb server in QEMU.

- **Questions about the topic or our lab**   
Nothing speicial.