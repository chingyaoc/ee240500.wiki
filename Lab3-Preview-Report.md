**Lab3 Preview Report**
===================


**Topics**
------------

 - Cross-compiler tool chains
 - CMake

**Cross-compiler tool chains**
-------------
- **Introduction**  
A cross compiler is a compiler capable of creating executable code for a platform other than the one on which the compiler is running. Sometimes a platform could be infeasible for a compiler to run on, such as for the microcontroller of an embedded system, here a cross compiler come in handy! It could generate an executable for the embedded system to run. For example, my MP3 player have an extremely small computer to run all the program to play some good music. However, it's not powerful enough to run a compiler, a file system, or a development environment, so we need a cross compiler to help us to do all things above.
        
- **Related parts of our lab**   
Our purpose is to compile program for ARM on a X86, so we need a cross-compiler which can produce executable in ARM instruction set. We install a cross-compiler tool chain on the Ubuntu Linux, using command ```sudo apt-get install``` to install ARM GCC and g++. We then generate an ARM executable and copy it to tftp’s root folder (/var/lib/tftpboot). Use Kermit to login and connect to the tftp sever on the host from board. And we can execute the cross-compiled program on board.     

- **Questions about the topic or our lab**   
Nothing speicial.
    
**CMake**
-------------
- **Introduction**    
        
- **Related parts of our lab**        

- **Questions about the topic or our lab**    
    