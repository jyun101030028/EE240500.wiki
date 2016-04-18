# Lab7 Preview Report 
### Topics
* Introduce Profiler
* Introduce Source code debugger: GDB 
* Introduce System Emulator: QEMU 

### Introduce profiler 效能分析工具
* **Introduction**  
  程式執行時，有90%的時間花在10%的代碼上，因此，怎麼把原始碼翻譯成目標碼將會決定一個程式的效能。當我們試圖提高效能，必須先知道性能瓶頸出現在哪裡。效能分析工具(profiler)提供我們每條代碼的時間分配表，幫助進行優化。效能分析工具會使用許多不同的技術，可能是以事件為基礎（Event-based）的、統計的、指令導向的，以及仿真的方法。
* **Related parts of our lab**  
  在Lab7的最後，使用OProfile來識別性能瓶頸。  


### Introduce Source code debugger: GDB
* **Introduction**  
  當程式執行的結果不正確，偵錯器可用來輔助找出錯誤在哪裡。有了偵錯器的幫助，我們可以逐行地執行程式、設定中斷點、檢視變數的值。GDB的全名為GNU debugger，是GNU軟體系統中的一套標準除錯器。許多Unix-like作業系統上都可以使用GDB，而現今GDB可支援的語言有C、C++、Pascal、Fortran。在為嵌入式系統進行偵錯時，GDB有遠端模式。在遠端模式下，GDB在一部機器A執行，而要進行偵錯的程式在另一部機器B執行，B會加裝Stub以便跟A的GDB溝通，A跟B可以都過USB Cable 或是 TCP/IP協定傳輸的各種網路進行溝通。


### Introduce System Emulator: QEMU
* **Introduction**  
  QEMU 是一個可以模擬 x86、x86_64、ARM、SPARC、SPARC64、PowerPC、PowerPC64、MIPS、m68k 與 SH-4 處理器的 open source 軟體。簡單說，QEMU 就是一套虛擬機器 (virtual machine) 的軟體。QEMU 提供二種模擬模式：
(1) User mode模擬模式，亦即是使用者模式。QEMU能啟動那些為不同中央處理器編譯的Linux程式。
(2) System mode模擬模式，亦即是系統模式。QEMU能模擬整個電腦系統，包括中央處理器及其他週邊裝置。它使得為系統源代碼進行測試及除錯工作變得容易。其亦能用來在一部主機上虛擬數部不同虛擬電腦。



### Reference
* **Profiler**
 http://coolshell.cn/articles/2967.html
* **QEMU**
 http://www.jollen.org/blog/2006/09/qemu.html

