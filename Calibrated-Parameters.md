#Calibrated Parameters

##Param files

* Toucy Full Setup : 
  * [ToucyFull_2016-08-x]()

###Full parameters list

**Failsafe**
  * Low battery = 10.5
  * Reserved mAh = 0 | 540 (Disabled | Min)

**Angle Max**
  * `ANGLE_MAX` = 2200 | 3000 (CX20 Default | Max) or 3500 | 4500 (F450 Default | Max)
  * Applied to all modes except Loiter

**Loiter**
  * WPNav : Loiter Speed = 500 | 1000 (CX20 Default | Max)
  * `WP_YAW_BEHAVIOR` = 0 | 1 (Don't change yaw | Target the next waypoint)

**Circle**
  * Panoramic : `CIRCLE_RATE` = 6 (sens horaire, 1 minute par tour) or -6 (sens antihoraire, 1 min p. t.) & `CIRCLE_RADIUS ` = 0 (m)
  * Alt-Hold on panoramic axis, then launch circle mode, throttle for altitude

**Land**
  * `LAND_SPEED` = 50 | 60 (CX20 Default | Max) in Cm/s

**Throttle**
  * `THR_MID` = 500 | 650 (CX20 Default | F450 Gimbal ?) in %*10 of Throttle


-
**Notes**

  * Compass magnetic declination `COMPASS_DEC` =
    * 0°46' (Toucy Maison)
  * Compass offsets `COMPASS_OFFSx` =
    * -77X -31Y -39Z (Toucy Champs Route, Gimbal, New LED)
  * Compassmot `COMPASS_MOT` =
    * 23% (Toucy Maison, Gimbal, New LED)
  * Weight =
    * 1.350g (Gimbal, Xiaomi, without Battery)

-
**References**

1. Links :
  * CX20 Tutoriel : http://multi-rotor-fans-club.com/viewtopic.php?f=40&t=15057  
  * APM Settings for F450 : https://airhigh.wordpress.com/2014/11/06/apm-parameter-settings-for-f450-quadcopter/
  * ArduCopter documentation : http://ardupilot.org/copter/index.html
  
- - - - -
***Not Ready***  

* Xiaomi (Test saturation HSV AWB, Photogrammetry Lens correction, Lens protectors print, Focus HDMI)
* Gimbal (3.2.1 ROI test, Vis mousse rondelles & Lens hood filter)
* Lipo (1000mAh for Gimbal & LED ?)
* APM (3.2.1 custom ?, Altitude error, Throttle dead, Yaw turn drift, ThrMid & R/P rate & T accel test, Mousse baro verif, Sonar, Vibration plate ?)
* Doc : http://ardupilot.org/copter/docs (Advanced configuration)