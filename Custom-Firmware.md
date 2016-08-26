#Custom Firmware

###Compilation

- ArduPilot Wiki : http://ardupilot.org/dev/docs/building-ardupilot-with-arduino-windows.html

- ArduPilot CX20 Repo : https://github.com/funtastix/ardupilot/tree/ArduCopter-3.2.1
- ArduPilot Standard Repo : https://github.com/ArduPilot/ardupilot/tree/ArduCopter-3.2.1

###Flash

- VEILLER A CE QUE LE CABLE RESTE CONNECTE TOUT AU LONG DE LA MISE A JOUR !

- Télécharger le firmware (fichier xxxxxxx.hex)
- Connecter le quad avec le câble et lancer Mission Planer
- Cliquer sur CONNECT
- Aller dans Config Tuning - Full Parameter List
- Faire une sauvegarde (Save to file) des paramètres dans un fichier
- Cliquer sur DISCONNECT
- Aller dans Initial Setup, Install firmware
- Cliquer sur Load Custom Firmware et choisir celui que l'on a téléchargé
- Laisser le firmware s'installer jusqu'à la fin (1 étape chargement, 1 étape vérification)
  * If you get a verification error.. don't unplug it just click on the quad icon and load version 3.2.1 or 3.1.5 you can some times save the brick
- Cliquer sur CONNECT
- Aller dans Config Tuning - Full Parameter List
- Réinstaller dans le quad (Load from file - Write Params) ses paramètres sauvegardés
- Vérifier ses paramètres qui doivent être inchangés


**Notes**

- Telemetry Custom : http://discuss.ardupilot.org/t/telemetry-radio-and-cherson-cx-20-apm-3-1-5/3540/5
- CX20 Sonar : https://www.youtube.com/watch?v=Fu89L8fJt-w
- CX20 Param after upload : https://quadcopter-robotics.blogspot.fr/2015/05/upgrading-firmware-to-315-cheerson.html
- ArduPilot changelog : https://github.com/ArduPilot/ardupilot/blob/master/ArduCopter/ReleaseNotes.txt