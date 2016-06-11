**求婚機器人 Gesture Recognition Propose Robot**
----------------
使用webcam偵測手部並搭配Open CV辨認手勢(Gesture Recognition)，並依據手勢操作自走車。    
不同的手勢會有不同的功能，Ex 直走轉彎，原地旋轉，自動停車。   
機器人搭載超聲波偵測功能，當走到求婚對象前，會自動播放選定之求婚歌曲，不同手勢可以操控不同的歌曲。
![](http://i.imgur.com/6pEzs2j.jpg)
**How to run**
----------------
由於經過多次嘗試，直接在跑程式Nitrogen6X並不能直接開啟window和webcam。   
因此此次project採用了Qt programming介面，採用Qt project的方式進行操控。      
在Nitrogen6X上的webcam負責擷取即時影像，再經由openCV判斷手勢，   
最後由xBee來進行Boe-Bot Robot和Nitrogen6X的溝通。   
藉由window的切換，即時的手勢判斷資訊能夠**直接**顯示在Nitrogen6X的螢幕上。     
手勢1,2,3,4分別為前進/左轉/右轉/後退，而握拳代表手勢0，使車子停止動作。  
若已走到求婚對象前方，將會自動播放浪漫求婚歌曲，所選擇的歌曲也能由手勢控制。   


**Implementation Details**
-------------
有關HTML和javascript的編程基本上都是參考網路上的API所寫成，並將其與原本的```sensors-RGraph.html```結合，
使其能接收關於三軸加速器的資訊。為了獲得壓力資訊我也有修改```kl25_sensors.c```，以下簡單介紹主要功能的實作過程。

**1  How to run openCV in Qt?**     
起初嘗試將影像的處理擺在```ImageProcess.cpp```中(見下圖)，然而這樣會衍伸兩個問題。   
1. 顯示速度     
若在```ImageProcess.cpp```中進行影像處理，在經過實測後會發現整體系統會延遲約兩秒。    
2. 視窗切換     
由於```mainWindow```和```subWindow``` ui上的不同，在進行切換時會遇到技術上的問題。    
因此無法及時在Nitrogen6X的螢幕上顯示當前的手勢預測結果。

```
HEADERS += ImageCapture.h ImageProcess.h \
    mainWindow.h \
    xbee.h
FORMS += \
    subwindow.ui \
    mainwindow.ui
SOURCES += ImageCapture.cpp \
           ImageProcess.cpp \
           main.cpp \
    mainWindow.cpp \
    xbee.cpp
```      
      
**2  Gesture Recognition**      
首先我們先設定roi (Region of Interest)，設定一個矩形以供手勢偵測。      
我將畫面設定在左上方偏中間，然後我們將其轉成灰階，方便辨識。   
```
Rect roi(340,100,270,270);
img_roi=img(roi);
cvtColor(img_roi,img_gray,CV_RGB2GRAY);
```
接著我們使用```threshold```進行segmentation，在經由 ```findContours```找出輪廓。
```
threshold(img_gray,img_threshold,0,255,THRESH_BINARY_INV+THRESH_OTSU);
findContours(img_threshold,contours,hierarchy,CV_RETR_EXTERNAL,CV_CHAIN_APPROX_SIMPLE,Point());
```    

然後我們使用```convexityDefects```來計算輪廓缺陷，代表手指與手指間的空隙。
```
convexityDefects(contours[i],hull[i],defects[i]);
```
一但其大於我們所設定的值，我們便知道該處代表兩根手指的分界點。    
藉由此種方式我們能夠推算目前roi中手指的數目。

![](http://i.imgur.com/kpaTxFK.png)

**3  XBee control**    
首先我們必須先將xbee讀入(記得```#include "xbee.h"```)。
```
xbee = new Xbee("/dev/ttyUSB0");
```
接著根據不同的手勢傳送不同的字元
```
if(count==1){
    strcpy(a, "1 ONE");
    xbee->setDir('1');
    xbee->start();
}
```

**4  Boe-Bot Robot Control**   
改良自Lab11的code，使其能接收來自Nitrogen6X的字元。      
再根據不同字元進行相對應的操作。像'1'所對應的就是前進。     
```
case '1':
    servo_speed(18, -20); 
    servo_speed(19, 20); 
    pause(500);
    break;
```
此外Boe-Bot也會由超聲波感測和求婚對象的距離，一但小於設定值，便切換至求婚模式，播放求婚歌曲。
```
// distance
distance = ping_cm(17);
// music play
music(ch);
```


**List of software or hardware components**
-------------
- **Software**   
    1. Simple IDE
    2. Qt
    3. OpenCV 
- **Hardware**
    1. Boe-Bot Robot
    2. Nitrogen6X

**Schematic & Flow Diagram**
-------------


**Codes**
-------------
存在repository中的Final資料夾，車子的code存於Propeller-Boe-Bot-Receiver，Qt的code存在Qt-opencv。

**Reference**
-------------
gesture recognition: https://github.com/AmeyCaps/hand-gesture-recognition-opencv