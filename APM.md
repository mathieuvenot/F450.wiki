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

**Notes**

  * ***To Test*** :
    * PID : P = 0.15 or P = 0.05, I = 0.1
    * https://airhigh.wordpress.com/2014/11/06/apm-parameter-settings-for-f450-quadcopter/
    * WP_YAW_BEHAVIOR = 1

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

()  