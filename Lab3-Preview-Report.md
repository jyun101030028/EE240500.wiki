# Lab3 Preview Report 
### Topics
* Introduce Cross-compiler tool chains 
* Introduce CMake 

### Introduce Cross-compiler tool chains
* **Introduction**  
 Cross-compiler(交叉編譯器)指的是，在一個工作環境中產生出在另一個工作環境所能執行程式的工具軟體。Cross compiler通常在資源豐富的電腦上執行，因為compiler是一個很大的程式，需要大量且快速的計算，而ARM CPU的記憶體容量相對小，資源相對有限，所以我們需要透過cross compiler來轉換某個程式語言給ARM CPU，ARM CPU才能執行。 
* **Related parts of our lab**  
 相對於Nitrogen 6X使用的ARM架構，x86擁有較大的記憶體空間及快速的運算能力。所以我們會先在x86 PC上進行cross compiler，產生ARM CPU可以執行的程式碼。這次實驗中，我們在Ubuntu Linux上安裝好cross compiler toll chain供往後的實驗使用。 

### Introduce CMake
* **Introduction**  
 CMake為「cross platform make」的縮寫，以下介紹幾個特點：
1.Open-source
2.支援不同平台
3.可將Build和原本程式碼分開。不分開稱為in-place build，而分開的情況稱為out-place build。out-place build的附加功能就是同樣一包套件可以同時編譯成不同平台的binary並且分別放在不同的目錄中。
4.支援cache加快編譯速度。

* **Related parts of our lab**  
 步驟1.4中 Modify Root Filesystem，我們編譯及安裝OpenCV，接著使用cmake來設置支援OpenCV的cross compiler。
* **Questions about the topic or our lab**
 步驟1.4的解說當中「 In this part, we will mount the ext3 image file and compile/install OpenCV into the extracted rootfs directory ($PRJROOT/rootfs). And finally, we create and install another ext3 image file (which includes the new OpenCV) on the Nitrogen6X board for a test.」，看不懂這個步驟的意義是什麼。