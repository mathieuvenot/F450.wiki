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

  * Connect the RC_Pitch Signal PIN to RX "AUX2", FC_Pitch Signal PIN to APM Motor8 Signal, and FC_Roll Signal PIN to APM Motor7 Signal

**Settings**

1. Windows Driver :  
  * Driver : [CP210x_VCP](https://github.com/mathieuvenot/F450/tree/master/Gimbal/CP210x_VCP_Windows)  

2. Software setup :  
  * SimpleBGC : [SimpleBGC 2_2b2](https://github.com/mathieuvenot/F450/tree/master/Gimbal/SimpleBGC_GUI_2_2b2)
  * Xiaomi Yi BGC & APM FC profile : [XiaomiYi-APM_2016-08-10.profile](https://github.com/mathieuvenot/F450/blob/master/Gimbal/XiaomiYi-APM_2016-08-10.profile) (*To update*)

3. SimpleBGC main settings :  
  * Basic : See screenshot below  
  * RC Settings : Roll = EXT_ROLL (-30 / 30), Pitch = EXT_PITCH (0 / 90)  

4. Mission Planner camera gimbal settings :  
  * Go to MP, then Initial Setup, Optional Hardware, Camera Gimbal
  * Tilt = RC8, Servo limits = 1000 / 2000, Angle limits = 0 / 90, Input Ch = Disabled
  * Roll = RC7, Servo limits = 1000 / 2000, Angle limits = -30 / 30, Input Ch = Disabled

5. Jello :
  * Set camera at 60fps
  * Balance propellers
  * Upgrade The Gimbal Vibration Dampers (insert foam ear plugs into the original damping balls)
  * Verifier serrage (vis, boulons, etc)

**References**

1. Images :
  * ![](https://github.com/mathieuvenot/F450/blob/master/Gimbal/XiaomiPIDs.png?raw=true)  
  * ![](https://github.com/mathieuvenot/F450/blob/master/Gimbal/ConnectionDiagram_SimpleBGC.PNG?raw=true)  

2. Links :  
  * Eachine Light-2D Xiaomi Yi : http://wiki.thesystemwerks.com:8080/xwiki/bin/view/Multirotors/Eachine+Light+2D  
  * SimpleBGC 2.2b2 : http://www.basecamelectronics.com/downloads/8bit/
  * Improve accuracy Basecam 8bit : https://www.youtube.com/watch?v=hii5YAncazc
  * Controlling external devices : http://www.rcgroups.com/forums/showthread.php?t=2333925
  
- - - - -
***Not Ready***  

(Pitch orientation auto target to ROI from Tower.  
MP "Point Camera Here" don't work, but Servo command work if no Camera Gimbal settings.)  