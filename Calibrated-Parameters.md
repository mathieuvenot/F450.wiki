#Calibrated Parameters

##Param files

* Toucy Full Setup : 
  * [ToucyFull_2016-08-x]()

###Compass


-
**Notes**

  * ***To Do*** :
    * Xiaomi (Photogrammetry, Lens protectors print, Focus new Lens HDMI, Lens correction)
    * Gimbal (ROI test, Jello ? PID or earplugs dampers)
    * Compass (Mag quand Yaw rapide, ou changement de cap ?)
    * Lipo (1000mAh for Gimbal & LED maybe RX)
    * AutoTune (Reponse trop violent couche le quad a la verticale et chute apres vitesse en arriere quand contre bascule en avant, trop lent quand recule a cause poids devant)
    * APM (Loiter deconne wobble et reaction lente si vitesse ou contre ordre direction, Reaction altitude correction trop lente, Logbitmask ?, Loiter ou AltHold stationnaire puis chute comme landing a cause chute tension ?, Couvrir baro avec mousse verif & Vibration plate, Accelerometer decalibrate INS_GYROFFS_XYZ)

  * Compass magnetic declination `COMPASS_DEC` =
    * +0°32' (Samois)  
    * +0°46' (Toucy Maison)  
  * Compass offsets `COMPASS_OFFSx` =
    * -34X -15Y -69Z (Toucy Maison, Gimbal, Old LED)
    * -79X -28Y -43Z (Toucy Maison, Gimbal, New LED)
  * Compassmot `COMPASS_MOT` =
    * 16% (Toucy Maison, Gimbal, Old LED)  
    * 23% (Toucy Maison, Gimbal, New LED)
  * Weight =
    * 1.350g (Gimbal, Xiaomi, without Battery)