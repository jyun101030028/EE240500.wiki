# Lab6 Preview Report 
### Topics
* Introduce root file system build tools

### Introduce root file system build tools
* **Introduction**  
    Filesystem:每種作業系統所設定的檔案屬性及權限並不相同，因此在我們分割磁碟後，需要進行格式化，作業系統才能使用這個檔案系統。例如，windows98以前的微軟作業系統使用的是FAT16；Linux使用的則是EXT2(Linux second extended file system)。

    Root filesystem 是構成 filesystem 的最小集合，它包含所有 Linux 開機時需要的檔案及資料夾，如 initrd 、init.d裡的各項服務，、/etc、/proc、/lib等，而且位置全都是從根目錄（ / ）開始，它可以算是整個 filesystem 的源頭。在嵌入式系統中， root filesystem 通常包含了能滿足各種基本使用的工具，如 ls 、 mount 等，之後如果需要額外的儲存空間或檔案則是再透過 mount 來把其他的儲存裝置掛載進來。建立一個Root filesystem可以說是在建立一個基本的Linux系統，讓kernel在開機後，進入user mode執行使用者程式。

    Linux在嵌入式市場越來越具優勢，其優點有提供開放原始碼、客製化、支持許多網路協議、可靠性高。Yocto Project是一個用來協助建立 Linux嵌入系統的專案，Yocto專案包含建立客製Linux發行版本的各種工具，可以讓對Linux嵌入系統不熟的人也可透過這個工具來建立自已的Linux 發行版本。


* **Related parts of our lab**  
   本次實驗要練習從無到有建立檔案系統、製作映像檔、加入新的包裹，以及一個Yocto最大的特點：客製化多媒體分層。
* **Reference**
*http://www.autooo.net/utf8-classid105-id112415.html

*http://welkinchen.pixnet.net/blog/post/5442023-embedded-linux-%E6%8A%80%E8%A1%93%E8%88%87%E6%A6%82%E5%BF%B5%E8%A7%A3%E6%9E%90

*http://linux.vbird.org/linux_basic/0230filesystem.php