#FPV

###Setup for Xiaomi Yi FPV with EasyCap

**Wiring**

1. Receiver :  
  * Input = +12V DC / (-)--(o--(+)  
  * Power supply adapter +220V : Slider = +12V / T.I.P = (-)  
    * For Car +12V, use always Futaba plug, Power supply Input = (-)--(o--(+)  
  * Channel 1 = PIN 1 Up . 2 Up . 3 Up . 4 Up

2. Transceiver : [1.2][A.B.C.D.E]  
  * [1.2] : Power = [(+12V).(GND)]  
  * [A.B.C.D.E] : C = Signal (Yellow from Xiaomi) / E = GND (Black from Xiaomi)  
  * Channel 1 = PIN 1 Down . 2 Down . 3 Down . 4 Down 

**App settings**  

SMI Grabber Dev (Somagic EasyCap SM-USB 007) only working on Windows  
- Driver : [Easycap-by-VkJose.zip](https://github.com/mathieuvenot/F450/blob/master/FPV/Easycap-by-VkJose.zip) (Win8_64) 
 
Xiaomi Yi Settings  
- Activate "AV Output"  

Mobius ActionCam (Works out of the box)  


**References**

1. Images :
  * ![](https://github.com/mathieuvenot/F450/blob/master/FPV/FPV_Switch.jpg?raw=true)

2. Links :
  * RX/TX Switches inverted : http://forum.flitetest.com/showthread.php?9704-RC305-and-T351-Problems  
  * Easycap driver : https://visser.io/2015/06/easycap-drivers-for-windows-8-1/  
  
- - - - -
***Not Ready***  

(Fake Easycap, need a UTV007 or SKT116)  
  * Easycap Streaming : http://autodroid.mybb.us/viewtopic.php?id=21  
  * Tower Custom Video : https://github.com/DroidPlanner/Tower/wiki/Custom-video-stream
  * Tower UVC : https://github.com/DroidPlanner/Tower/wiki/Uvc-video-stream  