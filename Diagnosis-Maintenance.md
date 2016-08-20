#Diagnosis & Maintenance


###Experiencing

**Loiter**

  * Toilet Bowl = Bad compass calibration
  * Not stable = Bad accelerometer calibration and PID (Auto-Tune)

**AltHold**

  * Descending : Copter slowly descends or climbs until the pilot retakes control in stabilize. Normally this is caused by not having the throttle stick in the mid position. This commonly happens when the pilot is switching into AltHold from a manual flight mode (like Stabilize) on a copter that does not hover at mid throttle.  
Momentary altitude loss of 1m ~ 2m when the copter levels out after a high speed forward flight. This is caused by an aerodynamic effect which leads to a momentary low pressure bubble forming on the top of the copter where the flight controller is mounted which leads the altitude hold controller to believe it is climbing so it responds by descending.
  * Close to ground : Altitude hold becomes erratic when the vehicle is close to the ground or during landing. This can be caused by the barometer being affected by pressure changes created by prop-wash.


###Diagnosing

**Terminal Tests**

  * "In Terminal, you can type "test", then "motors". They should all spin in their proper CW & CCW directions (as indicated on the arms themselves) and should all sound about the same. It will start at Motor#1 M1 but instead of following the true X4 diagonal-like M# pattern, it will instead ... proceed Clockwise around quad (so it's test order is M1, M4, M2, M3).
  * You can type Exit and Help to navigate menu structure. Some other good tests are baro (barometer) and ins (gyro/ accelerometer). Move quad and watch values change. They also preform a calibration test at the beginning that likely would not pass if module is bad. When finished in Terminal, click Disconnect button in top right."


**Mechanical Failures**

  * These appear in the log as a sudden divergence in the desired roll and pitch vs the vehicles actual roll and pitch.
  * Visible in the dataflash logs by graphing the ATT message’s Roll-In vs Roll and Pitch-In vs Pitch and to a lesser extent in the NavYaw vs Yaw.
  * tlogs are generally more difficult to use in this case because although we have nav_roll and nav_pitch which hold the desired roll and pitch, they are only updated when in RTL, Loiter or Auto flight modes.
  * in AC3.1 (and higher) Roll-In and Pitch-In only hold the desired roll and pitch while in stabilize mode. When in an autopilot mode you must look at the NTUN messages’s DRol and DPit.


**Vibrations**

  * High vibrations cause the Copter’s accelerometer based altitude and horizontal position estimates to drift far off from reality which leads to problems with alt hold (normally rocketing into the sky) or Loiter (drifting).
  * graphing the dataflash’s IMU message’s AccX, AccY and AccZ values. The AccX and AccY values (primarily used for horizontal position control) should be between -3 and +3 m/s/s and the AccZ should be between -15 and -5 m/s/s.
  * Tlog’s RAW_IMU xacc, yacc and zacc can also be used but their update is much slower (generally less than 10hz) than the dataflash log (50hz) so it becomes more difficult to see whether the changes in accelerometer values are due to the copter moving or are just vibrations.


**Compass interference**

  * Graphing the tlog’s mag_field (found under “CUSTOM”) and throttle (found under VFR_HUD).
  * mag_field fluctuates when the throttle is raised but only moves around by about 10% ~ 20%.
  * The length of the mag_field can be anywhere from 120 ~ 550 depending upon where in the world the vehicle is but it is normally around 330.
  * Compass offsets should be between -150 ~ 150. These are found in the tlog’s SENSOR_OFFSET group as mag_ofs_x, mag_ofs_y, mag_ofs_z. They can also be seen in the parameters as COMPASS_OFS_X, COMPASS_OFS_Y, COMPASS_OFS_Z.


**GPS Glitch**

  * Graphing the GPS_RAW_IT group’s “eph” and “satellites_visible” values. An hdop value of 1.5 (displayed as 150) or lower is very good. Over 2.0 (i.e. 200) indicates a bad position value. The number of satellites falling below 9 is also bad. 


**Power Problems**

  * Graphing the Tlog’s VFR_HUD alt (the combined accelerometer + barometer altitude estimate) and Tlog’s GLOBAL_POSITION relative_alt.
  * Changes in the board voltage can also be a sign of a power problem. Variations of 0.10 to 0.15 volts are normal. Beyond that could be a sign that other devices sharing the power source with the APM are causing ripples in the power supply.
  * Board voltage graphing using Tlog HWSTATUS’s Vcc.


**Unexpected ERRORS and Failsafes**

  * There are 5 failsafes that can be activated: Throttle Failsafe, GPS Failsafe, GCS Failsafe (ground station failsafe), Battery Failsafe and the Fence.
  * Look in the dataflash logs and filter the 1st column by “ERR”.  
1: Main (never used)  
2: Radio  
ECode 1: “Late Frame” which means the APM’s onboard ppm encoder did not provide an update for at least 2 seconds  
ECode 0: error resolved which means the ppm encoder started providing data again  
3: Compass  
ECode 1: the compass failed to initialise (likely a hardware issue)  
ECode 2: failure while trying to read a single value from the compass (probably a hardware issue)  
ECode 0: above errors resolved  
4: Optical flow  
Ecode 1: failed to initialise (likely a hardware issue)  
5: Throttle failsafe  
ECode 1: throttle dropped below FS_THR_VALUE meaning likely loss of contact between RX/TX  
ECode 0: above error resolve meaning RX/TX contact likely restored  
6: Battery failsafe  
ECode 1: battery voltage dropped below LOW_VOLT or total battery capacity used exceeded BATT_CAPACITY  
7: GPS failsafe  
ECode 1: GPS lock lost for at least 5 seconds  
ECode 0: GPS lock restored  
8: GCS (Ground station) failsafe  
ECode 1: updates from ground station joystick lost for at least 5 seconds  
ECode 0: updates from ground station restored  
9: Fence  
ECode 1: altitude fence breached  
ECode 2: circular fence breached  
ECode 3: both altitude and circular fences breached  
ECode 0: vehicle is back within the fences  
10: Flight Mode  
ECode 0 ~ 10: the vehicle was unable to enter the desired flight mode  
(0=Stabilize, 1=Acro, 2=AltHold, 3=Auto, 4=Guided, 5=Loiter, 6=RTL, 7=Circle, 8=Position, 9=Land, 10=OF_Loiter)  
11: GPS  
ECode 2: GPS Glitch  
ECode 0: GPS Glitch cleared  
12: Crash Check  
ECode 1: Crash detected  
13: Flip  
ECode 2: Flip abandoned (because of 2 second timeout)  
14: AutoTune  
ECode 2: Bad Gains (failed to determine proper gains)  
15: Parachute  
ECode 2: Too low to deploy parachute  
16: EKF/InertialNav Check  
ECode 2: Bad Variance  
ECode 0: Bad Variance cleared  
17: EKF/InertialNav Failsafe  
ECode 2: EKF Failsafe triggered  
18: Baro glitch  
ECode 2: Baro glitch  
ECode 0: Baro glitch cleared  



###Maintenance

* 