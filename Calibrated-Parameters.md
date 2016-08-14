#Calibrated Parameters

##Param files

* Toucy Full Setup : 
  * [ToucyFull_2016-08-x]()

###Compass


-
**Notes**

  * ***To Do*** :
    * Motors (Brulant a part un)
    * Xiaomi (Photogrammetry, Hood lens cover)
    * Gimbal (ROI test, Jello ? PID Power)
    * Compass (Mag quand Yaw rapide, ou changement de cap)
    * AutoTune (Reponse trop violent couche le quad a la verticale et chute apres vitesse en arriere quand contre bascule en avant, impossible lancer Autotune cause THR_MID ?, Loiter deconne wobble, PID defaults ? without autotune PID)

  * Compass magnetic declination `COMPASS_DEC` =
    * +0°32' (Samois)  
    * +0°46' (Toucy Maison)  
  * Compass offsets `COMPASS_OFFSx` =
    * -34X -15Y -69Z (Toucy Maison, Gimbal, Old LED)
    * -79X -28Y -43Z (Toucy Maison, Gimbal, New LED)
  * Compassmot `COMPASS_MOT` =
    * 16% (Toucy Maison, Gimbal, Old LED)  
    * 25% (Toucy Maison, Gimbal, New LED)