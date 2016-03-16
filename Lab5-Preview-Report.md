# Lab5 Preview Report 
### Topics
* Introduce Accelerometers
* Introduce Web framework like ruby on rails, django, etc.

### Introduce Accelerometers
* **Introduction**  
    加速度感測器是測量加速度的裝置。由於在地球上到處都有重力，加速器主要量測自身的相對運動。加速器是怎麼感測加速度呢？大致上分為三大類，最常見的為電容式加速器。原理是利用電容原理，兩片電容板之間的距離與電容值的關係。首先，一片帶電板固定在晶片上，另一片以彈簧接在第一片帶電板上。當有加速度產生，兩片板子之間的距離改變，便可從電容值的改變推算出加速度的大小。多軸加速器是以多組電容板來測得各個方向的加速度，可以進一步辨識出移動、震動，以及各種手勢產生的加速度〈例如打蒼蠅、挖鼻孔〉。
* **Related parts of our lab**  
    本次實驗步驟2.5使用到加速器來抓取資料。加速器是Freescale公司的FRDM-KL25Z及MMA7660FC(Optional)版本，另外還有一個控觸感測器、一個紅色LED燈。他們會放在KL25 微控制器上，透過USB溝通。


### Introduce Web framework like ruby on rails, and django
* **Introduction**  
    Ruby是一套源自日本的程式語言，而Ruby on rails是一套便於快速開發網頁應用程式的框架。Rails標榜了兩個設計理念：1. 慣例大於設定（convention over configuration），在多數的情況下都使用 Rails 預設的設定，而減少手動去指定各項參數 2. 不重複（Don’t repeat yourself），盡量減少重複的程式碼複製貼上到各處，而用比較有架構、組織的方式重用。

    另一個有名的網路架構是Django，可以透過Python來進行開發，許多著名網站都是使用Django來架設，像是Pinterest、Instagram。Django使用MTV(Model-Template-View)架構，有以下幾個特點：1. 免費開放原始碼 2.著重快速開發、高效能 3. 遵從 DRY ( Don't Repeat Yourself ) 守則，致力於淺顯易懂和優雅的程式碼

* **Related parts of our lab**  
    這次lab似乎沒有使用到這兩個網路架構？
