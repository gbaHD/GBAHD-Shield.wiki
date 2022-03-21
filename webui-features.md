# WebUI Features

The WebUI makes updating the ESP32, gbaHD-Shield and Bitstreams much easier than before.
After your gbaHD is in your local WiFi it looks for the newest releases on GitHub for the gbaHD-Shield, gbaHD-Bitstreams or ESP32-Firmware.
If an Update is available you'll be able to install it over the air.

* The SEA Board has not the stronges WiFi - place your gbaHD near to your Router to update it. Otherwise use the offline-Update (https://github.com/ManCloud/GBAHD-Shield/wiki/nicetoknowmisc)

![](https://github.com/ManCloud/GBAHD-Shield/blob/ae744786cd165d3edcde0a0546a382a3b8b08de1/static/wiki/ota-update.png)

The WebUI also detects, when the ESP32 and the gbaHD-Shield are communicating with eachother as shown in the Screenshot under "Detected: Yes"

* BT Pairing:
The ESP32 is always in PairingMode - you can disable Bluetooth in the WebUI.
To Pair your Controller turn on the gbaHD with the newest Software, Put your preferred controller in Pairingmode (refer to the manufacturer manual how to do that). After a few seconds the controller should be paired - you can check the serial monitor on the webui for any errors.

Switch / X-Input-Mode works best!