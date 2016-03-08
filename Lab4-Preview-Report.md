**Lab4 Preview Report**
===================


**Topics**
------------

 - Network file systems

**Network file systems**
-------------
- **Introduction**  
Network File System (NFS) is a distributed file system protocol, allowing a user on a client computer to access files over a computer network much like local storage is accessed. In the other words, we can view and optionally store and update file on a remote computer just like they were on the user's own computer. Both of them require TCP/IP installed since the NFS server and client use TCP/IP as the program that sends the files and updates back and forth.                  Although NFS is the most popular network file system on UNIX and Linux systems, it's certainly not the only choice. On ***Windows*** systems, Server Message Block (also known as ***CIFS***) is the most widely used option. By the way, NFS has been extended to the Internet with WebNFS, allowing clients to access a file system over the internet using a simplified, firewall-friendly protocol.

- **Related parts of our lab**   
We will setup an NFS server on the host in this lab, using NFS directory as the root file system for board. This make us no longer need prepare rootfs files in SD card. We can now use NFS to setup the U-boot process to download kernel from server and boot directly form RAM.

- **Questions about the topic or our lab**   
Nothing speicial.