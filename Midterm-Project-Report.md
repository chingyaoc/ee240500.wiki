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

**How to run**
----------------
在ubuntu本機上開啟由Nitrogen6X當作server所架設的網頁，並將三軸加速器接上Nitrogen6X，使其能接收操控資訊。
若尚未接上三軸加速器網頁會通知您必須接上三軸加速器。
網頁上有按鈕可以切換模式並選擇功能。選擇完畢後可以由三軸加速器操控紅色跑車。畫面右方將會顯示當前軌跡。
若第一次使用次系統建議開啟教學模式，系統將會自動為您規劃停車路徑。
完成駕駛後可以選擇重播模式觀看前一次的停車記錄。
詳細資訊請見下方 flow diagram。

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