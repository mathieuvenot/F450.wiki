#Gimbal

###Gimbal setup (FPV Brushless PTZ)

**Wiring**

1. PIN Roll & Pitch :  

| RC_Pitch  | RC_Roll | FC_Pitch | FC_Roll |
| ------------- | ------------- | ------------- | ------------- |
| ***Signal*** | Signal | ***Signal*** | ***Signal*** |
| +5V | +5V |
| GND| GND|
| ------------- | ------------- | ------------- | ------------- |
| Board | Board| Board | Board|   

  * Connect only the RC_Pitch Signal PIN to RX "AUX2" (Old version)
  * Connect the RC_Pitch Signal PIN to RX "AUX2", FC_Pitch Signal PIN to APM Motor8 Signal, and FC_Roll Signal PIN to APM Motor7 Signal

**Settings**

1. Windows Driver :  
  * Driver : [CP210x_VCP](https://github.com/mathieuvenot/F450/tree/master/Gimbal/CP210x_VCP_Windows)  

2. Software setup :  
  * SimpleBGC : [SimpleBGC 2_2b2](https://github.com/mathieuvenot/F450/tree/master/Gimbal/SimpleBGC_GUI_2_2b2)
  * Xiaomi Yi BGC Profile : [XiaoMiYi_Current.profile](https://github.com/mathieuvenot/F450/blob/master/Gimbal/XiaoMiYi_Current.profile)  
  * Xiaomi Yi BGC & APM FC profile : [XiaomiYi-APM_2016-08-10.profile](https://github.com/mathieuvenot/F450/blob/master/Gimbal/XiaomiYi-APM_2016-08-10.profile)

3. SimpleBGC main settings :  
  * Basic : See screenshot below  
  * RC Settings : Roll = No Input, Roll = -25 / 25, Pitch = -45 / 90  

**References**

1. Images :
  * ![](https://github.com/mathieuvenot/F450/blob/master/Gimbal/XiaomiPIDs.png?raw=true)  
  * ![](https://github.com/mathieuvenot/F450/blob/master/Gimbal/ConnectionDiagram_SimpleBGC.PNG?raw=true)  

2. Links :  
  * Eachine Light-2D Xiaomi Yi : http://wiki.thesystemwerks.com:8080/xwiki/bin/view/Multirotors/Eachine+Light+2D  
  * SimpleBGC 2.2b2 : http://www.basecamelectronics.com/downloads/8bit/
  
- - - - -
***Not Ready***  

(Pitch orientation auto target to ROI from Tower)  