If you have an existing gbaHD setup with an gbaHD-Shield (v20210406 or newer) you'll have to 
* make some modifications to the gbaHD-Shield itself (solder two wires)
* program the new TWI-Firmware onto the ATMEGA
* program the ESP32 of the SEA Board with the new firmware and create the wifi.cfg

First we start with the two additional wires for the TWI-Bootloader:
![](https://github.com/ManCloud/gbahd-shield.private/blob/acfca33ce61517bf9e35b2db624399337296d981/static/wiki/shied_twi_wires_kicad.png)
![](https://github.com/ManCloud/gbahd-shield.private/blob/acfca33ce61517bf9e35b2db624399337296d981/static/wiki/shied_twi-wires_board.jpg)

You don't need to lift the PIN on the ATMEGA - simply solder onto it.

Now we program the new TWI-Firmware to the ATMEGA
[Program the gbaHD-Shield](https://github.com/ManCloud/GBAHD-Shield/wiki/ProgramShield)

After that we program the ESP32 of the SEA Board with the new firmware
[Program the SEA Board](https://github.com/ManCloud/GBAHD-Shield/wiki/Setup-Guide-Spartan-Edge-Acceelerator-Board#programming-the-spartan-edge-board)

Now take your SD-Card out of the SEA Board and delete all of the files on it.
Create an wifi.cfg-file in the root of your SD Card and open it.
Put the your wifi credentials into the wifi.cfg with the followig scheme:

```
ssid=MyWifiSSID
password=MyWifiPasswordIsSecure
```

Put the SD Card back in to the SEA Board and Startup the SEA-Board. The SD Card is only needed for the first startup to store the wificreds in the ESP32s config.

On the first boot the SEA Board will communicate over the TWI with the gbaHD-Shield and upload its firmware from the ESP32-SPIFFS-filesystem to the gbaHD-Shield. This takes some seconds and the SEA Board will restart automatically.

When everything goes right the gbaHD should be accessable over wifi at http://gbahd.local and your GBA / GBASP which is connected over the ffc-cables should boot up.
