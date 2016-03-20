**Automatic Parking Vehicle**
----------------

**Objective**
-------------
使用三軸加速器操控網頁中的模擬載具,使其停入指定停車格，並記錄車子路徑。
期末時搭配影像處理，使車子自動尋找停車位並停入。

**List of software or hardware components**
-------------
- **Software**   
    1. JavaScript
    2. HTML
    3. OpenCV (final)
- **Hardware**
    1. Accelermeter
    2. Boe-Bot Robot (final)

**Schematic or flow diagram of your system**
-------------
midterm : accelerometer(操控載具)->host(server)->website(顯示路徑)
final : 使用webcam顯示當前路況空照圖，並用OpenCV自動辨識停車格。規劃路線後以先前模擬好的演算法停入車位，並搭配超聲波感測與障礙物之距離以免相撞。完全停入停車格後搭配蜂鳴器告知駕駛人已成功停入車位。
