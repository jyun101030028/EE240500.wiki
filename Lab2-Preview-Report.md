# Lab2 Preview Report 
### Topics
* Introduce TFTP Server 
* Introduce U-boot 

### Introduce TFTP Server
* **Introduction**  
 Trivial File Transfer Protocol, is a protocol for transferring data between clients and hosts. TFTP is suitable for transferring files which are not complicated and consumes little space of memory. There's a transferring mechanism to ensure the data arriving the destination. When a server send data through TFTP, a clock will start to count. A period of time is set to examine whether the data has arrived an appointed router. If the router doesn't receive the data, TFTP will resend the data again.
* **Related parts of our lab**  
 We install a tftp server on Ubuntu host, and serve kernel and Ramdisk rootfs files on the tftp server.
 

### Introduce U-boot
* **Introduction**  
 The U-Boot utility is a multi-platform, open-source, universal boot-loader with comprehensive support for loading and managing boot images, such as the Linux kernel. 
* **Related parts of our lab**  
 To access these boot files, we first boot our board into U-Boot and setup U-Boot environments to use internet (for tftp access).  
 