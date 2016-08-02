#APM

###Wiring

1. Typical quadcopter :

  * ![](https://github.com/mathieuvenot/F450/blob/master/APM/Cablage-APM.jpg?raw=true)

  * ![](https://github.com/mathieuvenot/F450/blob/master/APM/CX20_wiring.jpg?raw=true)

  * ![](https://github.com/mathieuvenot/F450/blob/master/APM/APM_252_v50_pinouts.jpg?raw=true)

  * ![](https://github.com/mathieuvenot/F450/blob/master/APM/CX20%20LED%20Ind%20Circuit.jpg?raw=true)

  * ![](https://github.com/mathieuvenot/F450/blob/master/APM/a8329532-115-LED_pinout1.jpg?raw=true)

-
###Calibration

**Firmware**

  * CX20 Factory 3.1.2 Custom (for Telemetry) : [CX20_Factory_3.1.2_Custom.hex](https://github.com/mathieuvenot/F450/blob/master/APM/Firmware/cx20%20factory%203.1.2%20MissionPlanner.hex.zip)

**Setup**

  * Frame Type : X
  * Compass : 

**Notes**

  * ***To Test*** :
    * PID : P = 0.15 or P = 0.05, I = 0.1
    * https://airhigh.wordpress.com/2014/11/06/apm-parameter-settings-for-f450-quadcopter/
    * WP_YAW_BEHAVIOR = 1
    * "In Terminal, you can type "test", then "motors". They should all spin in their proper CW & CCW directions (as indicated on the arms themselves) and should all sound about the same. It will start at Motor#1 [M1] (aka Forward-Starboard Motor) but instead of following the true X4 diagonal-like M# pattern, it will instead ... proceed Clockwise around quad (so it's test order is M1, M4, M2, M3).  
You can type Exit and Help to navigate menu structure. Some other good tests are baro (barometer) and ins (gyro/ accelerometer). Move quad and watch values change. They also preform a calibration test at the beginning that likely would not pass if module is bad. When finished in Terminal, click Disconnect button in top right."

  * Compass magnetic declination `COMPASS_DEC` =
    * +0°32' (Samois, Empty)  
    * +0°45' (Toucy Maison, Empty)  
  * Compass offsets `COMPASS_OFFSx` =
    * -39X -24Y -39Z (Toucy Maison, Empty)  
  * Compassmot `COMPASS_MOT` =
    * 21% (Toucy Maison, Empty)  

-
###Settings

-
**References**

1. Links :
  * Calibration & Wiring APM : http://drone-about.fr/2015/08/07/controleur-de-vol-apm-2-6-pour-multicoptere/#  
  * CX20 Tutoriel : http://multi-rotor-fans-club.com/viewtopic.php?f=40&t=15057  
  
- - - - -
***Not Ready***  

(AutoTune PID)  
(Wobble, Loiter, Drift on release stick)  
(Yaw random problem in Loiter, Alt-Hold)