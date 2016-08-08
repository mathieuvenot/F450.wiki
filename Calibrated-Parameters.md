#Calibrated Parameters

##Param files

* Toucy Full Setup : 
  * [ToucyFull_2016-08-x]()

###Compass


-
**Notes**

  * ***To Do*** :
    * Compassmot
    * Gimbal APM Control (RC8 as Input, RC8 as Motor Output 8)
    * AutoTune (AltHold, Test with Tower and remove CH8 AutoTune in MP if Ok)

  * ***To Test*** :
    * PID : P = 0.15 or P = 0.05, I = 0.1
    * https://airhigh.wordpress.com/2014/11/06/apm-parameter-settings-for-f450-quadcopter/
    * "In Terminal, you can type "test", then "motors". They should all spin in their proper CW & CCW directions (as indicated on the arms themselves) and should all sound about the same. It will start at Motor#1 [M1] (aka Forward-Starboard Motor) but instead of following the true X4 diagonal-like M# pattern, it will instead ... proceed Clockwise around quad (so it's test order is M1, M4, M2, M3).  
You can type Exit and Help to navigate menu structure. Some other good tests are baro (barometer) and ins (gyro/ accelerometer). Move quad and watch values change. They also preform a calibration test at the beginning that likely would not pass if module is bad. When finished in Terminal, click Disconnect button in top right."

  * Compass magnetic declination `COMPASS_DEC` =
    * +0°32' (Samois, Empty)  
    * +0°45' (Toucy Maison, Empty)  
  * Compass offsets `COMPASS_OFFSx` =
    * -34X -15Y -69Z (Toucy Maison, Empty)  
  * Compassmot `COMPASS_MOT` =
    * 21% (Toucy Maison, Empty)  
