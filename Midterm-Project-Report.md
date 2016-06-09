**Parking System Simulator**
----------------
使用三軸加速器操控網頁中的模擬載具,使其停入指定停車格，並記錄車子路徑。    
高度真實模擬現實載具，能夠精確操控前輪旋轉角度，且進行加速減速。    
詳細Demo參考https://www.youtube.com/watch?v=AX3j-FbJ71s.

**3 Different Map**
----------------
系統內建三種地圖，分別模擬路邊停車(street parking)，直行停車(direct parking)和倒車入庫(back to garbage)。

![](http://i.imgur.com/mXJdUDP.png)

**Teaching Mode and Replay Mode**
----------------
模擬器支援停車教學系統，產生模擬路徑以供新手參考。
完成駕駛後，會自動紀錄路徑並顯示在畫面(四輪軌跡)，且可以重播先前的駕駛。

![](http://i.imgur.com/pO80TLI.png)

**List of software or hardware components**
-------------
- **Software**   
    1. JavaScript
    2. HTML
    3. OpenCV (final)
- **Hardware**
    1. Accelermeter
    2. Nitrogen6X

**Schematic & Flow Diagram**
-------------
midterm : accelerometer(操控載具)->host(Nitrogen6X)->website(顯示路徑)

![](http://i.imgur.com/VT3qQYN.png)

**Codes**
-------------
存在repository中的page資料夾，demo使用網頁為index_copy.html.