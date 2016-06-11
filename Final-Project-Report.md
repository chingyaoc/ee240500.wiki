**求婚機器人 Gesture Recognition Propose Robot**
----------------
使用webcam偵測手部並搭配Open CV辨認手勢(Gesture Recognition)，並依據手勢操作自走車。    
不同的手勢會有不同的功能，Ex 直走轉彎，原地旋轉，自動停車。   
機器人搭載超聲波偵測功能，當走到求婚對象前，會自動播放選定之求婚歌曲，不同手勢可以操控不同的歌曲。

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

**1  How to handle informations from 3-Axis Accelerometer?**     
在function keypress_handler中，我分別對三個不同的旋轉角度(d1,d2,d3)設定臨界值     
一但超過臨界值車子便會依照設定行動。```car.speed```是車子的速度，```car.wheelAngle```是前輪的旋轉角度。   
而d4則是代表三軸加速器上的壓力測量器，感測到壓力時便會執行煞車的程序。
```
function keypress_handler(d1, d2, d3, d4){
  if (d4[10] > 0.3)
  {
      carBreak = true;
      car.speed = 0;
  }
  else if(d2[10] < -2500)
  {
      rotateRight = true;
      if(car.wheelAngle < car.wheelMaxAngle)
         car.wheelAngle = car.wheelAngle+car.wheelRotationStep;
  }
  else if(d2[10] > 2500)
  {
      rotateLeft = true;
      if(car.wheelAngle > -car.wheelMaxAngle)
         car.wheelAngle = car.wheelAngle-car.wheelRotationStep;
  }
  else if(d1[10] >  2000)
  {
      accelerate = true;
      car.speed = 1.5;
  }
  else if(d1[10] < -2000)
  {
      decelerate = true;
      car.speed = -1.5;
  }
  else{
      carBreak = true;
      if(car.speed > 1 )
      {
          car.speed -= 1;
      }
      else if(car.speed < -1)
      {
          car.speed += 1;
      }
      else 
      {
	  car.speed = 0;
      }
  }
}
```

**2  Mode Selection**     
我用```form```去implement網頁中的旋轉鈕。
此網頁總共有三個form，分別選擇地圖，教學模式開關和重播模式。
下面為教學模式開關之範例code。
```
<form name="form2">
  <select name="mode">
    <option value="teach">Teaching Mode</option>
    <option value="self">Selfdriving Mode</option>
  </select>
</form>
```

**3  Implement Replay Mode**    
由於javascript的陣列可以自動allocate新的值，因此我便initialize一個空的陣列以供儲存歷史資訊。
```
var speed_memory = [];
var angle_memory = [];
var memoryCounter = 0;
var replayCount = 0;
```

若選擇的是即時駕駛模式，```speed_memory```和```angle_memory```會自動根據```memoryCounter```為時間軸紀錄當前操作。
若為重播模式，則會根據```replayCount```來重複進行前一次的操作。重新駕駛後會洗掉過去的紀錄。
```
if(form == "realtime"){
    GetJsonData();
    memoryCounter += 1;
    speed_memory[memoryCounter] = car.speed;
    angle_memory[memoryCounter] = car.wheelAngle;
    keypress_handler(d1, d2, d3, d4);
}
else if(form == "replay") {
    replayCount += 1;
    if(replayCount < speed_memory.length) {
    car.speed = speed_memory[replayCount];
    car.wheelAngle = angle_memory[replayCount];
}
```

**4  Draw the Map and Path**   
地圖和路徑的繪製都是用canvas所畫，詳細內容可以參考repository中的```Midterm/index.html```。
```
var canvas = document.createElement('canvas');
var w = canvas.width = 900;
var h = canvas.height = 1050;
var c = canvas.getContext('2d');
document.body.appendChild(canvas);
```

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
存在repository中的Midterm資料夾，demo使用網頁為index.html.
相關javascript也寫在該html檔中。若尚未連接三軸加速器網頁會顯示警告訊息。