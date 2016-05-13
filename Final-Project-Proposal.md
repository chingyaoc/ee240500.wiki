**Gesture Control Vehicle**
----------------

**Objective**
-------------
使用webcam偵測手部並搭配Open CV辨認手勢(Gesture Recognition)，並依據手勢操作自走車，記錄車子路徑。
不同的手勢會有不同的功能，Ex 直走轉彎，原地旋轉，自動停車...

**List of software or hardware components**
-------------
- **Software**   
    1. OpenCV (Python) 
    2. C/C++
- **Hardware**
    1. Nitrogen6X
    2. Boe-Bot Robot
    3. Wireless Xbee

**Schematic or flow diagram of your system**
-------------
Webcam(手部影像)->host(server)->OpenCV(手部辨識)->指令分析->Wireless Xbee->Boe-Bot Robot (指令執行)
使用webcam顯示手部影像，並用OpenCV自動辨識手勢，而自走車將會依據指定手勢執行指令。