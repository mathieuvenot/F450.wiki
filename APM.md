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
  * How to update / reflash firmware : https://www.youtube.com/watch?v=USD_9SpUgfg

**Setup**

Pick the following order for calibration process.

  * Frame Type : X, default profile = 3DR-Quad-X4 RTF

    * ![](https://github.com/mathieuvenot/F450/blob/master/APM/Frame.jpg?raw=true)

  * Compass :

    * ![](https://github.com/mathieuvenot/F450/blob/master/APM/Compass.jpg?raw=true)
    
    * Safe distances for compass calibration :
      * 6” (15 cm) minimum: Metal rim glasses, pen/pencil, metal watch band, pocket knife, metal zipper/buttons, belt buckle, batteries, binoculars, cell phone, keys, camera, camcorder, survey nails, metal tape measure.
      * 18” (50 cm) minimum: Clipboard, data collector, computer, GPS antenna, 2-way radio, hand gun, hatchet, cell phone case with magnetic closure.
      * 6 ft (2 m) minimum: Bicycle, fire hydrant, road signs, sewer cap or drain, steel pole, ATV, guy wire, magnets, chain-link fence, bar-wire fence, data collectors that use a magnet to hold the stylus.
      * 15 ft (5 m) minimum: Electrical box, small car/truck, powerline, building with concrete & steel.
      * 30 ft (10 m) minimum: Large truck, metal building, heavy machinery.

  * Radio : (Check "AUX2", not wiring from RX to APM, check for Gimbal Pitch auto-orient)

  * Flight Modes :

    * ![](https://github.com/mathieuvenot/F450/blob/master/APM/Modes.jpg?raw=true)

  * Accelerometer : Do not perform the press the Calibrate Level button (only use Calibrate Accel button). It is important that the vehicle is kept still immediately after pressing the key for each step. The level position is the most important to get right as this will be the attitude that your controller considers level while flying.

  * ESC :
    - Démonter les hélices
    - Débrancher le UBEC 5V qui alimente le RX
    - Brancher un PC sur la prise micro-usb de l'APM
    - Allumer la radio avec les gaz à 0, puis les mettre à fond
    - Rebooter l'APM une 1ère fois (bouton Reset)
    - Rebooter l'APM une 2ème fois (bouton Reset)
    - Brancher une batterie --- 2 bips
    - Remettre les gaz à 0 ---> bips d'initialisation habituels
    - Monter les gaz progressivement à fond
    - Redescendre les gaz progressivement à 0
    - Donner des petits coups de gaz
    - Débrancher la batterie puis le PC

**Tarmac**

  * RC : https://www.youtube.com/watch?v=icymlH0y9gI
    * SWB (left) = 1 (down) & SWA (right) = 0 (up)
    * AUX1 & AUX2 on center = 0
    * Throttle on center = 50% (neutral)
    * Launch calibration by keeping the Trim Forward Up (on the right of the On/Off button) and turn RC On
    * Sticks calibration by turning them 3 rounds, starting up, and recenter them by up at the end
    * AUX1 then AUX2 calibration by turning them on side to side then center (0)
    * Finish calibration by switching SWB to 0 (up)

  * Compass : https://www.youtube.com/watch?v=51GJJhqt8Bg
    * (3 à 5mn de vol en mode Manuel/Stabilize (SWB sur 0, SWA sur 0) = Auto calibration compas)
    * SWB et SWA sur 0 (up)
    * Brancher alim XT60 drone et RC en meme temps, avec Stick directionnel en bas à droite
    * Relache le stick une fois que la LED gauche clignote Rouge et Orange
    * 3 tours à plat (horizontal)
    * 3 tours plan vertical
    * Retour a l'horizontal puis repose à terre
    * Debrancher l'alim XT60 drone
    * Couper la RC

  * Auto-Trim : https://www.youtube.com/watch?v=49BCD3Rej4k
    * Quand changement de charge (modification du centre de gravité) ou Crash qui peut deregler les accelerometres
    * Sans vent
    * Verifier que tous les Trim soient centrés (bip long)
    * SWB et SWA sur 0 (up)
    * Brancher alim XT60 drone, puis la RC une fois que le drone est pret
    * Stick des gaz en bas à droite, pour armement, mais attendre que la LED gauche clignote Rouge et Orange
    * Decollage
    * Faire un stationnaire jusqu'a que la LED gauche passe Rouge fixe
    * Atterrissage
    * Désarmement (stick des gaz en bas a gauche jusqu'a ce que la LED gauche clignote Rouge) pour enregistrer les parametres Auto-Trim
    * Debrancher l'alim XT60 drone
    * Couper la RC

  * Auto-Tune :
    * Brancher Canal 8 (APM) sur AUX2 (RX)
    * Sur MP, decocher "Lock Pitch and Roll values" dans Extended Tuning
    * Assigner Ch8 = AutoTune
    * Et "Write Params" pour sauvegarder
    * AUX2 Off sur position (-) à gauche, On sur (+) à droite
    * Toujours Off avant decollage
    * Decollage
    * Alt-Hold à 5 - 8 m du sol
    * Activer Auto-Tune (AUX2 On (+) a droite)
    * Le laisser faire, 2min environ, le ramener si derive
    * On atterrit avec l'AutoTune sur On si on veut enregistrer les nouveaux PID, sinon on atterrit en Off pour revenir aux anciens
    * Debrancher l'alim XT60 drone puis couper la RC


![](https://github.com/mathieuvenot/F450/blob/master/APM/calibr10.jpg?raw=true)

-
###Settings

**Failsafe**
  * Low battery = 10.5
  * Reserved mAh = 540

**Angle Max**
  * `ANGLE_MAX` = 2200 | 3000 (CX20 Default | Max) or 3500 | 4500 (F450 Default | Max)
  * Applied to all modes except Loiter

**Loiter**
  * WPNav : Loiter Speed = 500 | 1000 (CX20 Default | Max)
  * `WP_YAW_BEHAVIOR` = 1 (Target the next waypoint)

**Circle**
  * Panoramic : `CIRCLE_RATE` = 6 (sens horaire, 1 minute par tour) or -6 (sens antihoraire, 1 min p. t.) & `CIRCLE_RADIUS ` = 0 (m)
  * Traveling : `CIRCLE_RATE` = 6 (sens horaire, 1 minute par tour) or -6 (sens antihoraire, 1 min p. t.) & `CIRCLE_RADIUS ` = 5 | 20 (m)
  * Alt-Hold on axis of panoramic or circle circumference, then launch circle mode, throttle active

**Land**
  * `LAND_SPEED` = 50 | 65 (CX20 Default | Max) in Cm/s

**Throttle**
  * `THR_MID` = 500 | ? (CX20 Default | ?) in % of Throttle

**Notes**

  * ***To Test*** :
    * PID : P = 0.15 or P = 0.05, I = 0.1
    * https://airhigh.wordpress.com/2014/11/06/apm-parameter-settings-for-f450-quadcopter/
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
**References**

1. Links :
  * Calibration & Wiring APM : http://drone-about.fr/2015/08/07/controleur-de-vol-apm-2-6-pour-multicoptere/#  
  * CX20 Tutoriel : http://multi-rotor-fans-club.com/viewtopic.php?f=40&t=15057  
  * Guide to build a F450 quadcopter : http://www.garagedrones.com/?p=9
  * ArduPilot FC Initial Setup : http://www.garagedrones.com/?p=76
  * CX20 ESC Calibration : http://www.multi-rotor-fans-club.com/viewtopic.php?f=40&t=17298
  * APM Settings for F450 : https://airhigh.wordpress.com/2014/11/06/apm-parameter-settings-for-f450-quadcopter/
  * ArduCopter documentation : http://ardupilot.org/copter/index.html
  
- - - - -
***Not Ready***  

(AutoTune PID)  
(Wobble, Loiter, Drift on release stick)  
(Yaw random problem in Loiter, Alt-Hold)