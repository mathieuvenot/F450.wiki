#Calibrated Parameters

##Param files

* Toucy Full Setup : 
  * [ToucyFull_2016-08-x]()

###Compass


-
**Notes**

  * ***To Do*** :
    * LED (Compass calib and compassmot, compass calib to redo on site)
    * Xiaomi (Focus ?, Photogrammetry, Test without scripts or with sharpness script addition and lens correction, strips on video by props ?)
    * Gimbal (APM Control, Test ROI, point camera target, PID reponse un peu plus rapide quand AutoTune)
    * Compass (Mag quand Yaw rapide, ou changement de cap)
    * AutoTune (Tower don't work, Reponse trop violent couche le quad a la verticale et chute, ATC_ACCEL to test & RC_FEEL parameter to 0.25, Save profile to github)

  * Compass magnetic declination `COMPASS_DEC` =
    * +0°32' (Samois)  
    * +0°46' (Toucy Maison)  
  * Compass offsets `COMPASS_OFFSx` =
    * -34X -15Y -69Z (Toucy Maison, Gimbal)
    * - X - Y - Z (Toucy Voiture Champs, Gimbal)
  * Compassmot `COMPASS_MOT` =
    * 16% (Toucy Maison, Gimbal)  