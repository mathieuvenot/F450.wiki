#Xiaomi Yi

###Xiaomi Yi setup and custom scripts

**Wiring**

1. Micro USB to +5V & AV OUT :  
  * Micro USB : Xiaomi Yi  
  * [Red.Black] : DC +5V Input (Red = +5V Input, Black = GND)  
  * [Yellow.Black] : FPV Transceiver (Yellow = Signal, Black = GND)  

**Scripts**  

  * SuperView Script (*Outdated*)  
    - Waffle 8.2 : [Waffle 8.2 Folder](https://github.com/mathieuvenot/F450/tree/master/Xiaomi-Yi/WaffleV8.2) 
    - AutoRec 10s : [AutoRec 10s Folder](https://github.com/mathieuvenot/F450/tree/master/Xiaomi-Yi/AutoRec_10s) 
    - SuperView (Day/35Mbps/Flat) + AutoRec 10s : [SU-Day-35-Flat_10s](https://github.com/mathieuvenot/F450/tree/master/Xiaomi-Yi/SU-Day-35-Flat_10s) 

  * **XIMODE**
    - Download and install "Custom 1.2.13 firmware 35 mbps"
    - Download and install XIMODE
    - Download and install Telnet on android


**Settings**

App Main Settings  
- Device settings : "Emergency Backup", Video Standard "NTSC", LED "Status Light Only", Auto Power Off "Never"

XIMODE
- Read_me for settings and how to use : [XIMODE_READ-Me](https://github.com/mathieuvenot/F450/blob/master/Xiaomi-Yi/XIMODE_READ_ME.txt)
  1.	Click and hold the shutter button (top button to start filming etc.)
  2.	Now start the camera with the front power button. (keep holding the shutter button)
  3.	After the front LED has stopped blinking (reading process finished), the top small red LED near
	the	shutter button should light up. (keep holding the shutter button)
  4.	Now press within 6 seconds the front power button to choose the script.
	Each time a "click/press" has been registered, the WIFI LED will light one time up (blue LED
	on the side)
	Press once 			-> XIMODE-AUTO			will be loaded
	Press twice 		-> XIMODE-NORMAL 		will be loaded
	Press three times 	-> XIMODE-NIGHT 		will be loaded
	Press four times 	-> XIMODE-YITUNE 		will be loaded
	Press five times 	-> XIMODE-SupYiView 	will be loaded
	Press six times 	-> XIMODE-NIGHTLAPSE 	will be loaded
	Press seven times 	-> XIMODE-CUSTOM 		will be loaded
	Press eight times 	-> XIMODE-CUSTOM2 		will be loaded
	
	After the x-pressed times, NOW you can stop holding the shutter button.	
  5.	The front LED starts to blink and the device will reboot.
	Now wait about 10seconds, don't press any further buttons, the device will reboot, and load 
	YOUR CHOSEN SCRIPT.
  6.	The long beep indicates that the script has been loaded, and the amount of flashing times of
	the front LED indicates which script has been loaded.


**References**

1. Images :
  * ![](https://github.com/mathieuvenot/F450/blob/master/Xiaomi-Yi/AVOUT.jpg?raw=true)  

2. Links :  
  * SuperView Script : http://fpvlab.com/forums/showthread.php?45118-Xiaomi-Yi-SuperView-Mod-(-more!)
  * XIMODE : https://xs-sol.com/ximode-xiaomi-yi-modes-superview-protune/
    * Custom 1.2.13 firmware 35 mbps : https://dashcamtalk.com/forum/threads/xiaomi-yi-custom-firmware-with-lastest-revision.13557/   
  
- - - - -
***Not Ready***  

(Photogrammetry Lens Correction)  
(Power Xiaomi Yi from +5V wire with UBEC)