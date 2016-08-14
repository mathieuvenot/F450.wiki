#Diagnosis & Maintenance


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



###Maintenance

* 