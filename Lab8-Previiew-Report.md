# Lab8 Preview Report 
### Topics
* Introduce Linux device driver 
* Introduce GPIO & I2C 

### Introduce Linux device driver
* **Introduction**  
 Linux device driver 可分成 3 種類型：1.character device driver 2.block device driver 3.network device driver
而驅動程式本身可分成 2 個層面來討論：1.virtual device driver:往上層支援 Linux kernel 所提供的 Virtual File System 層，並藉此實作 system calls。使用者可透過 system call interface 與 device driver 溝通。 2.physical device driver: 往下層使用 Linux kernel 所提供的 device interface 來存取並控制實體硬體裝置，如何透過 I/O port 或 I/O memory來控制裝置，也就是與晶片組的溝通。
* **Related parts of our lab**  
 contents  
* **Questions about the topic or our lab**
 contents   

### Introduce GPIO & I2C
* **Introduction**  
 contents 
* **Related parts of our lab**  
 contents  
* **Questions about the topic or our lab**
 contents 

### Reference
* **Linux device driver**
  http://www.jollen.org/blog/2006/05/linux_1.html
