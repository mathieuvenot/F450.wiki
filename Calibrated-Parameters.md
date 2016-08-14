#Calibrated Parameters

##Param files

* Toucy Full Setup : 
  * [ToucyFull_2016-08-x]()

###Compass


-
**Notes**

  * ***To Do*** :
    * Motors (Brulant a part un, check taille helices pour 3S)
    * LED (Compassmot)
    * Xiaomi (Focus too close, Jello, Photogrammetry, Test with sharpness script, strips on video by props ?)
    * Gimbal (APM Control, ROI Tower failed, PID reponse un peu plus rapide quand AutoTune, Calib level)
    * Compass (Mag quand Yaw rapide, ou changement de cap)
    * AutoTune (Reponse trop violent couche le quad a la verticale et chute apres vitesse en arriere quand contre bascule en avant, ATC_ACCEL to test & RC_FEEL parameter to 0.25, Save profile to github, impossible lancer Autotune)

  * Compass magnetic declination `COMPASS_DEC` =
    * +0°32' (Samois)  
    * +0°46' (Toucy Maison)  
  * Compass offsets `COMPASS_OFFSx` =
    * -34X -15Y -69Z (Toucy Maison, Gimbal)
    * - X - Y - Z (Toucy Voiture Champs, Gimbal)
  * Compassmot `COMPASS_MOT` =
    * 16% (Toucy Maison, Gimbal)  