# Preparing the SD-Card

First we need to program the Spartan Edge Acceelerator Board (SEA-Board) and create a SD-Card for the config file (default.bit)

We start with the SD-Card:
Take an empty SD Card and format it FAT32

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
Keep an eye on the serial monitor, since you need to press the "BOOT"-Button on the SEA-Board to get the ESP into bootloader mode.
When you've done it the Upload should be visible in the Serial Monitor
