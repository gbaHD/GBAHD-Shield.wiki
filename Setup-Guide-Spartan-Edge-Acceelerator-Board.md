# Preparing the SD-Card

First we need to program the Spartan Edge Acceelerator Board (SEA-Board) and create a micro-SD-Card for the config file (default.bit)

We start with the SD-Card:
Take an empty micro-SD Card and format it FAT32

![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/SDCard.JPG)

In the root-directory of the sd card we need to create a folder called "overlay"

![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/overlay.JPG) 

and in this folder we put the default.bit file

![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/overlay1.JPG)

which we download from zwenergys GitHub:
https://github.com/zwenergy/gbaHD/tree/master/bitstream

Remove the SD Card from your computer and put it into the SEA-Boards SD Card slot

# Programming the Spartan Edge Board

Step 1: On the Spartan Edge Board we make sure, that the Powerswitch is in the "off" position:
![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/spartan_pwr_mode_off.jpg)

Step 2: and we also make sure, that the JTAG-Switch "Slave" is in the "on" Position:
![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/spartan_slave_jumper_on.jpg)

Step 3:
We download the newest "01LoadDefaultBitstream" from zwenergys GitHub - zwenergy recommends using this one over the one directly from Seeedstudio.com.
https://github.com/zwenergy/spartan-edge-esp32-boot/

In the .zip-File we extract the folder with the "01LoadDefaultBitstream.ino"
![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/defaultbitstream.JPG)

Now we open the .ino-file with ArduinoIDE. 
In the settings of ArduinoIDE we need to add additional boards, since the SEA-Board is not listed by default.
We take the URLs from the SeeedStudio-Wiki:

***
Stable release link: dl.espressif.com/dl/package_esp32_index.json
Development release link: dl.espressif.com/dl/package_esp32_dev_index.json
***

Copy the stable release link e.g and paste it under "Additional Boards Manager URLs:"
![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/arduinoideprefs.JPG)

Now we can go to "Tools -> Boards" and search for esp32 and install the repository:
![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/boardsmanager.JPG)

At this point connect the SEA-Board via USB-C with you computer and turn it on.

Now we choose the correct Board settings to Upload the sketch to the esp32
![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/esp32arduino.JPG)

Open the Serial Monitor in ArduinoIDE and change the BAUD-Rate to 115200.

At this point we can compile and upload the sketch to the esp32.
Keep an eye on the compile and the serial monitor, since you need to press the "BOOT"-Button on the SEA-Board to get the ESP into bootloader mode.
When you've done it correctly the upload should be visible in the log window and the serial monitor shows you, when the upload is finishied by outputting "run" multiple times

![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/sketch1.JPG)
![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/sketch2.JPG)

The ESP is now programmed - at this point every new firmware updates comes via an default.bit file which is placed on the sd card.

You need to set the Slave-switch to "off".

Nice to know: The Sketch only tells the fpga to look for the default.bit on the sd card to load it.

# Preparing the Spartan Edge Board

You need to solder on the header pins onto the SEA-Board - 2x 10 Pin, 2x 8 Pin, 1x 6 Pin
![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/spartan_w_pins.jpg)
![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/spartan_w_pins_soldered.jpg)

As an alternative you can solder the headers to the SEA-Board - 2x 10 Pin, 2x 8 Pin, 1x 6 Pin
![](https://github.com/ManCloud/GBAHD-Shield/blob/3e6fa44967859720217415d62e0ae1e8fdc98627/static/wiki/spartan_with_headers.jpg)
In that case you'll need to solder the header-pins to the Shield 
![](https://github.com/ManCloud/GBAHD-Shield/blob/3e6fa44967859720217415d62e0ae1e8fdc98627/static/wiki/shield_with_pins.jpg)

At the moment we have to solder a jumper on the underside of the SEA-Board to Provide 3,3v to the FPGA-Pins (The shield uses these pins for 3.3v and 5v)
![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/spartan_3v3_jumper_unpopulated.jpg)
![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/spartan_3v3_jumper_poplulated.jpg)

**!!! zwenergy is looking to fix this in software in a future update - it's possible, that the jumper has to be removed when this Firmware is applied !!!**

To provide the Power for the Shield the PWR_MODE-Jumper has to be switched "ON"
![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/spartan_pwr_mode_on.jpg)

# Tips when you have problems uploading the firmware onto the Spartan Edge
#1:
`01LoadDefaultBitstream:11:37: fatal error: spartan-edge-esp32-boot.h: 
No such file or directory
compilation terminated.
exit status 1
spartan-edge-esp32-boot.h: No such file or directory`

Try install the Library described under step 1 from this link: [Link](https://github.com/zwenergy/spartan-edge-esp32-boot/blob/master/README.md)

OR: Attach the spartan-edge-esp32-boot-master.zip it over "Sketch -> Include Library -> Add .zip-File" 

#2:
`esptool.py v3.0-dev
Serial port COM3
Connecting........_____....._____....._____....._____....._____....._____.....____Beim Hochladen des Sketches ist ein Fehler aufgetreten
_
A fatal error occurred: Failed to connect to ESP32: Timed out waiting for packet header`

Try holding the BOOT-Button the whole time, while uploading

#3: 
if you need driver try using these:
https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers

