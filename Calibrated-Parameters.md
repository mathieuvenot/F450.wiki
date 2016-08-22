#Calibrated Parameters

##Param files

* Toucy Full Setup : 
  * [ToucyFull_2016-08-x]()

###Compass


-
**Notes**

  * ***To Do*** :
    * Xiaomi (Ximode set to 1080p 60fps & autorec ?, Photogrammetry, Lens protectors print, Focus new Lens HDMI, Lens correction)
    * Gimbal (ROI test, Jello earplugs dampers, Artefact sun props)
    * Lipo (1000mAh for Gimbal & LED maybe RX)
    * AutoTune (Reponse trop violente ?, 625 < THR_MID < 750, Roll/Pitch rate control & Throttle accel to adjust, AHRS_TRIM to check)
    * APM (Save autotune profile with thr_mid set, Couvrir baro avec mousse verif & Vibration plate)

  * Compass magnetic declination `COMPASS_DEC` =
    * +0°32' (Samois)  
    * +0°46' (Toucy Maison)  
  * Compass offsets `COMPASS_OFFSx` =
    * -34X -15Y -69Z (Toucy Maison, Gimbal, Old LED)
    * -79X -28Y -43Z (Toucy Maison, Gimbal, New LED)
    * -  X -  Y -  Z (Toucy Champs Route, Gimbal, New LED)
  * Compassmot `COMPASS_MOT` =
    * 16% (Toucy Maison, Gimbal, Old LED)  
    * 23% (Toucy Maison, Gimbal, New LED)
  * Weight =
    * 1.350g (Gimbal, Xiaomi, without Battery)