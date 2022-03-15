# My Computer doesn't find the SEA Board anymore -.-
If your Computer doesn't recognize the SEA Board anymore or you have an USB-Device with an yellow exclamation mark in your devices manager then the chances are high, that the CP2102 chip on your SEA is fried. The whole dev team had at least one or two boards where this is the case.

Fortunately there are solderpads, where we can solder wires to and use an external CP2102-Programmer to program the ESP32.
![](https://github.com/ManCloud/GBAHD-Shield/blob/2898bdc746f415faa7c1b4f1a55ea9574a98d69b/static/wiki/cp2102_RXD.png)
![](https://github.com/ManCloud/GBAHD-Shield/blob/2898bdc746f415faa7c1b4f1a55ea9574a98d69b/static/wiki/sea_rxd.jpg)
![](https://github.com/ManCloud/GBAHD-Shield/blob/2898bdc746f415faa7c1b4f1a55ea9574a98d69b/static/wiki/cp2102_TXD.png)
![](https://github.com/ManCloud/GBAHD-Shield/blob/2898bdc746f415faa7c1b4f1a55ea9574a98d69b/static/wiki/sea_txd.jpg)

Then connect the external programmer to the Pins you've just soldered + 3v3 and GND. 3v3 and GND can be Found on the SEA Board broken out as Pins for Dupont-Connectors
![](https://github.com/ManCloud/GBAHD-Shield/blob/a50fe26bf17b666926a3660483b240e2373e4128/static/wiki/cp2101-programmer.jpg)
