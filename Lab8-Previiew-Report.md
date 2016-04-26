# Lab8 Preview Report 
### Topics
* Introduce Linux device driver 
* Introduce GPIO & I2C 

### Introduce Linux device driver
* **Introduction**  
 Linux device driver 可分成 3 種類型：1.character device driver 2.block device driver 3.network device driver 
 而驅動程式本身可分成 2 個層面來討論：1.virtual device driver:往上層支援 Linux kernel 所提供的 Virtual File System 層，並藉此實作 system calls。使用者可透過 system call interface 與 device driver 溝通。 2.physical device driver: 往下層使用 Linux kernel 所提供的 device interface 來存取並控制實體硬體裝置，如何透過 I/O port 或 I/O memory來控制裝置，也就是與晶片組的溝通。

### Introduce GPIO & I2C
* **Introduction**  
 GPIO: General purpose input/output可以分 
1.alternative function: 需要另外的driver來控制，如camera, hdmi, keypad. 
2.GPI: 從外部給CPU訊號。例如，EC控制power button，按下後，EC將GPI拉到high，CPU接受到high後，trigger wakeup source，之後系統繼續。 
3.GPO: 從CPU發出訊號。同樣的例子，EC也控制LED，當系統進入suspend，把某個接到EC的GPO拉成low，EC收到後，LED會變成橘色。 

  I2C: Inter-Integrated Circuit，中文叫作積體電路匯流排，是內部整合電路的稱呼，是一種串列通訊匯流排，使用多主從架構，由飛利浦公司在 1980 年代為了讓主機板、嵌入式系統或手機用以連接低速週邊裝置而發展。I2C的參考設計使用一個7位元長度的位址空間但保留了16個位址，所以在一組匯流排最多可和112個節點通訊。常見的I²C匯流排依傳輸速率的不同而有不同的模式：標準模式（100 Kbit/s）、低速模式（10 Kbit/s），但時脈頻率可被允許下降至零，這代表可以暫停通訊。而新一代的I²C匯流排可以和更多的節點（支援10位元長度的位址空間）以更快的速率通訊：快速模式（400 Kbit/s）、高速模式（3.4 Mbit/s）。


### Reference
* **Linux device driver**
  http://www.jollen.org/blog/2006/05/linux_1.html
* **GPIO**
  http://kezeodsnx.pixnet.net/blog/post/30257192-%E6%88%91%E6%89%80%E7%9F%A5%E9%81%93%E7%9A%84gpio
* **I2C**
  https://zh.wikipedia.org/wiki/I%C2%B2C 
  http://jyhshin3.blogspot.tw/2009/04/ic-inter-integrated-circuit.html