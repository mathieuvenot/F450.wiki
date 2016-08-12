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

3. Tlogs :

  * Extracting parameters and Waypoints
    * Open the mission planner’s Flight Data screen, Click on the Telemetry Logs tab, Press the “Tlog > Kml or Graph” button
    * Select “Extract Params” or “Extract WPs”
    * Extract Params will cause a .param file to be created along side the tlog. This file is tab separated and contains a full list of parameters (in the same order as they appear in the eeprom) along with their values during the flight.
    * Extract WPs will create one or more .txt files containing any missions uploaded to the APM/PX4. These files can be opened in the Mission Planner by switching to the Flight Plan screen, right-mouse-button clicking on the map and selecting “File Load/Save”, “Load WP File”.

  * Graphing data from a flight
    * Open the mission planner’s Flight Data screen, Click on the Telemetry Logs tab, Press the “Tlog > Kml or Graph” button, Press the “Graph Log” button
    * If you use the left mouse button the scale for the item will appear on the left of the graph. If you use the right mouse button it will appear on the right, Click the checkbox multiple times to cycle through all the possible colours, Change the zoom of the graph with your mouse’s middle wheel, by select an area of the graph with the left mouse button held down


**3D Power Module**

1. Wiring :  
  * Connect PowerModule to ADC
    * PIN 3 (VCurrent) = PIN 12 (Battery Current)
    * PIN 4 (Vbatt) = PIN 13 (Battery Volt)
    * PIN 5 (GND) = GROUND  

    ![](https://github.com/mathieuvenot/F450/blob/master/Telemetry-PowerModule/APM%20Power%20module%20pinout.jpg?raw=true)
    ![](https://github.com/mathieuvenot/F450/blob/master/Telemetry-PowerModule/PowerModule%20ADC.jpg?raw=true)

2. Calibration :

  * Au préalable, mesurer la tension d'une batterie pleine, puis la brancher
  * Dans Mission Planner, aller à l'écran "Battery Monitor" (optional hardware), et choisir les options :
    - 4: Voltage and Current
    - 0: Other
    - 2: APM2.5+ - 3DR Power Module
  * Dans la partie "Calibration", renseigner en "1.Mesured battery voltage" la valeur que l'on avait mesuré
avant de brancher la lipo. Le programme calcule alors le coefficient "3.Voltage divider", et l'écrit dans la mémoire du contrôleur. On doit alors retrouver sa valeur mesurée en "2.Battery voltage"
  * Renseigner ensuite la valeur en "6. Ampères par volt" = 23.0332 (F450 without gimbal and 2700mAh)
  * Déconnecter MP, faire un vol avec la télémétrie et Tower, et noter à la fin du vol le nombre d'Ampères
indiqués par Tower
  * Recharger la batterie, et noter le nombre d'Ampères à la fin de la charge
  * Revenir à l'écran "Battery Monitor" de Mission Planner, et renseigner la nouvelle valeur "6. Ampères par
volt" : Amp / Volt = Valeur initiale x (valeur mesurée / valeur indiquée)

3. Settings :

  * `BATT_AMP_PERVOLT` = 23.0332 (After calibration flight without Gimbal and the 2700mAh battery)


**References**

2. Links :

  * Power Module Install : https://quadcopter-robotics.blogspot.fr/2015/09/apm-power-module-install.html  


- - - - -
***Not Ready***  

()  