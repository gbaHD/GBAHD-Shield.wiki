# Programming the Spartan Edge Board
## Chrome-Based browser Setup
### Step 1:
Connect the SEA Board via USB-C to your PC and open [https://gbahd.github.io/](https://gbahd.github.io/) in an Chrome based browser.
![](https://github.com/ManCloud/GBAHD-Shield/blob/48f8e06b37522413f833a8ab4a523cd8bcbb4ec3/static/wiki/gbahd_io_1.png)

### Step 2:
Click on "connect"

![](https://github.com/ManCloud/GBAHD-Shield/blob/48f8e06b37522413f833a8ab4a523cd8bcbb4ec3/static/wiki/gbahd_io_2.png)

Select you SEA Board and click "connect" - if no device is shown head over to [Tips when you have problems uploading the firmware onto the Spartan Edge](https://github.com/ManCloud/GBAHD-Shield/wiki/Setup-Guide-Spartan-Edge-Acceelerator-Board#tips-when-you-have-problems-uploading-the-firmware-onto-the-spartan-edge)

![](https://github.com/ManCloud/GBAHD-Shield/blob/6f16c82c78b016b9998516fe4f951eca9ead8f5b/static/wiki/gbahd_io_3.png)

After the SEA Board is connected click on "Install GBAHD"

![](https://github.com/ManCloud/GBAHD-Shield/blob/6f16c82c78b016b9998516fe4f951eca9ead8f5b/static/wiki/gbahd_io_4.png)

Click "next" - optionally you can toggle the "Erase device" button"
![](https://github.com/ManCloud/GBAHD-Shield/blob/6f16c82c78b016b9998516fe4f951eca9ead8f5b/static/wiki/gbahd_io_5.png)

Click "INSTALL"

![](https://github.com/ManCloud/GBAHD-Shield/blob/6f16c82c78b016b9998516fe4f951eca9ead8f5b/static/wiki/gbahd_io_6.png)

If you get this error message click "back", hold your boot-button on your SEA Board and repeat the steps from clicking "install"

![](https://github.com/ManCloud/GBAHD-Shield/blob/6f16c82c78b016b9998516fe4f951eca9ead8f5b/static/wiki/gbahd_io_7.png)
![](https://raw.githubusercontent.com/ManCloud/GBAHD-Shield/56a3ca68b3b5e1a779d33add0699d798512786eb/static/wiki/sea_bootbutton.png)

The installation starts and will take about two minutes.

![](https://github.com/ManCloud/GBAHD-Shield/blob/6f16c82c78b016b9998516fe4f951eca9ead8f5b/static/wiki/gbahd_io_8.png)
![](https://github.com/ManCloud/GBAHD-Shield/blob/6f16c82c78b016b9998516fe4f951eca9ead8f5b/static/wiki/gbahd_io_9.png)

Congratulations! your SEA Board is programmed - head over to [Prepare your SD Card](https://github.com/ManCloud/GBAHD-Shield/wiki/Setup-Guide-Spartan-Edge-Acceelerator-Board/_edit#preparing-the-sd-card)

![](https://github.com/ManCloud/GBAHD-Shield/blob/6f16c82c78b016b9998516fe4f951eca9ead8f5b/static/wiki/gbahd_io_10.png)


## Windows Setup
### Step 1:
Create an empty folder on your desktop e.g. for all the following files.
Download the newest release of the SEA Firmware from here
[gbaHD-Shield Releases](https://github.com/ManCloud/GBAHD-Shield/releases)

Download the following files and put it into the folder you've just created on your desktop:
* gbaHD-avr.bin
* gbaHD-esp32-bootloader.bin
* gbaHD-esp32.bin
* gbaHD-partition-table.bin
* gbaHD-spiffs.bin

### Step 2: 

Download the newest esptool from: 
[esptool releases](https://github.com/espressif/esptool/releases)

and choose the correct operatingsystem for your needs. Extract it into the same folder on your desktop

### Step 3:
Connect your SEA Board over USB-C with your computer

### Step 4:
Check your DeviceManager and look for the COMPort the SEA-Board has occupied:

![](https://github.com/ManCloud/GBAHD-Shield/blob/00b09ed67b0e785283d43f26003ca7144b8fed3d/static/wiki/devicemanager.png)

If the SEA Board is not recognized correctly you'll need to install the CP2102-Driver:
[Troubleshooting](https://github.com/ManCloud/GBAHD-Shield/wiki/Setup-Guide-Spartan-Edge-Acceelerator-Board/_edit#tips-when-you-have-problems-uploading-the-firmware-onto-the-spartan-edge)

### Step 5:
open a CMD-Shell in that folder:

![](https://github.com/ManCloud/GBAHD-Shield/blob/695b8c40883c89ac43a4e76356956c4c10935db4/static/wiki/esptool-windows.png)
![](https://github.com/ManCloud/GBAHD-Shield/blob/5f5893d1f9ca9bf091b25506631da4b911bd3435/static/wiki/esptool-windows1.png)

### Step 6:
Now we need to upload the firmware to the SEA Board with the esptool.exe - this string is an example to do that. Turn the SEA Board on (either with its normal power switch or your case-switch and execute the command.

```
esptool.exe --chip esp32 -p <<COM4 e.g.>> -b 460800 --before=default_reset --after=hard_reset write_flash --flash_mode dio --flash_freq 40m --flash_size 4MB 0x1000 gbaHD-esp32-bootloader.bin 0x10000 gbaHD-esp32.bin 0x8000 gbaHD-partition-table.bin 0x290000 gbaHD-spiffs.bin
```
![](https://github.com/ManCloud/GBAHD-Shield/blob/54b80f1996eea902ef049a53489c29da937965fd/static/wiki/esptool-upload.png)
![](https://github.com/ManCloud/GBAHD-Shield/blob/56a3ca68b3b5e1a779d33add0699d798512786eb/static/wiki/sea_bootbutton.png)

The ESP is now programmed - at this point every new firmware updates comes via OTA - you can disconnect the SEA Board from your computer.

## # Mac-Setup
It's also possible for our Mac Users to perform this ;)

To findout which port the SEA Board will occupy start a Terminal with the SEA Board disconnected and type 
```
ls /dev
``` 
after that connect the SEA Board and execute the same command again.
The device that wasn't there before is the SEA Board.
If the esptool is not yet installed you can to that with 
```
brew install esptool
```

```
esptool.py esp32 -p <<PORT>>> -b 460800 --before=default_reset --after=hard_reset write_flash --flash_mode dio --flash_freq 40m --flash_size 4MB 0x1000 gbaHD-esp32-bootloader.bin 0x10000 gbaHD-esp32.bin 0x8000 gbaHD-partition-table.bin 0x290000 gbaHD-spiffs.bin
```
# Preparing the SD-Card

Take an empty micro-SD Card and format it FAT32

![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/SDCard.JPG)

In the root-directory of the sd card we need to create a config file called "wifi.cfg". Make sure the file extension is .cfg and not .cfg.txt or something like this.

![](https://github.com/ManCloud/GBAHD-Shield/blob/e904f8168e2bf12bc6f35a35ef23ecc597af0891/static/wiki/sdcard_wificfg.png) 

and in this file you put your wifi ssid and password

![](https://github.com/ManCloud/GBAHD-Shield/blob/e904f8168e2bf12bc6f35a35ef23ecc597af0891/static/wiki/sdcard_wificfg_1.png)

Remove the SD Card from your computer and put it into the programmed SEA Board.

# Preparing the Spartan Edge Board

You need to solder header onto the SEA-Board - 2x 10 Pin, 2x 8 Pin, 1x 6 Pin
![](https://github.com/ManCloud/GBAHD-Shield/blob/3e6fa44967859720217415d62e0ae1e8fdc98627/static/wiki/spartan_with_headers.jpg)
In that case you'll need to solder the header-pins to the gbaHD-Shield 
![](https://github.com/ManCloud/GBAHD-Shield/blob/3e6fa44967859720217415d62e0ae1e8fdc98627/static/wiki/shield_with_pins.jpg)

Solder a jumper on the underside of the SEA-Board to provide 3,3v to the FPGA-Pins (The shield uses these pins for 3.3v and 5v)
![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/spartan_3v3_jumper_unpopulated.jpg)
![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/spartan_3v3_jumper_poplulated.jpg)


To provide the Power for the Shield the PWR_MODE-Jumper has to be switched "ON"
![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/spartan_pwr_mode_on.jpg)

# Tips when you have problems uploading the firmware onto the Spartan Edge

#1: 
if you need driver try using these:
https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers

