The Flex makes the install on the one hand much quicker but also a bit harder, since the flex has to be soldered directly to the CPU pins and this pitch is very small.
But on the other hand you don't have to solder all these wires to the testpoints on the board which saves you a lot of time.

### Disclaimer: We've ordered the Flex-Cable from OSHpark and had mixed results with broken traces, bridges halfcut vias etc. Use them at your own risk and accept the fact, that you'll have to fix them yourself.

First solder on the 16pin ffc connector to the flex-cable:
![](https://github.com/ManCloud/GBAHD-Shield/blob/2898bdc746f415faa7c1b4f1a55ea9574a98d69b/static/wiki/ogba-flex_16pin.JPG)

Then you need to remove the resistor **R5** from the OGBA Mainboard, since it's in the way of the flex cable. Don't loose it, you'll need to add it onto the flex on the **R1-Pad**

Then align the flex with the CPU Pin - make sure it's aligned directly against the pins:
![](https://github.com/ManCloud/GBAHD-Shield/blob/e744ee03ae18b033ddf7c8d22f249761ef528d8b/static/wiki/ogba_flex_aligned.JPG)


Solder with a lot of flux and only a litle bit of solder.
![](https://github.com/ManCloud/GBAHD-Shield/blob/e744ee03ae18b033ddf7c8d22f249761ef528d8b/static/wiki/ogba-flex_soldered.JPG)

After you've soldered the flex in you should check for shorts between the pins and from the flex-connector to the CPU

Solder B+ and G from the flex to the BT+ and BT- points on the OGBA
![](https://github.com/ManCloud/GBAHD-Shield/blob/e7f7bbe91c44b5277c413cfb2907c70aa3a95809/static/wiki/ogba_vcc_gnd_.jpg)

desolder the power-button and bridge the the pins to have it power on the whole time (optional)
![](https://github.com/ManCloud/GBAHD-Shield/blob/17c3bf1b3fb3eebb81f3fcab2655593934c8b302/static/wiki/ogba_fixed-power.jpg)