#Telemetry & Power Module

###3DR Telemetry & Power Module settings

**3DR Telemetry**

1. Wiring :  

  * See the [Telemetry PDF](https://github.com/mathieuvenot/F450/blob/master/Telemetry-PowerModule/T%C3%A8l%C3%A8m%C3%A8trie%20CX20%20Open-Source.pdf) for Photo  
  
  | U | A | R | T | . |
  | ------------- | ------------- | ------------- | ------------- |  ------------- |
  | Red | Green | Yellow | Empty | Black |
  | VCC | TX | RX | Empty | GND |  

2. Settings :  

  * See the image below for Mission Planner settings  

  ![](https://github.com/mathieuvenot/F450/blob/master/Telemetry-PowerModule/Telemetry.png?raw=true)


**3D Power Module**

1. Wiring :  
  * Connect PowerModule to ADC
    * PIN 3 (VCurrent) = PIN 12 (Battery Current)
    * PIN 4 (Vbatt) = PIN 13 (Battery Volt)
    * PIN 5 (GND) = GROUND  

    ![](https://github.com/mathieuvenot/F450/blob/master/Telemetry-PowerModule/APM%20Power%20module%20pinout.jpg?raw=true)
    ![](https://github.com/mathieuvenot/F450/blob/master/Telemetry-PowerModule/PowerModule%20ADC.jpg?raw=true)

2. Calibration :

  * See the [Power Module PDF](https://github.com/mathieuvenot/F450/blob/master/Telemetry-PowerModule/T%C3%A8l%C3%A8m%C3%A8trie%20CX20%20Open-Source.pdf) for Calibration steps

3. Settings :

  * `BATT_AMP_PERVOLT` = 23.0332 (After calibration flight without Gimbal and the 2700mAh battery)


**References**

2. Links :

  * Power Module Install : https://quadcopter-robotics.blogspot.fr/2015/09/apm-power-module-install.html  


- - - - -
***Not Ready***  

(Power Module calibration with Gimbal, FPV and the 5200mAh battery)  