Programming/ Updating the Shield:

The Shield needs the firmware vom this GitHub-Repository to be able to control the GBAs buttons.

You can use an Arduino Nano e.g. for programing it.

First we need to upload the ArduinoISP Sketch onto the Nano. Connect it to your computer, start ArduinoIDE and open the ArduinoISP Sketch example:

![](https://github.com/ManCloud/GBAHD-Shield/blob/634654185879fcbda60d06f37ea7861997ab5249/static/wiki/arduinoide_isp_sketch.jpg)

Under "Tools -> Boards" we choose the Arduino we're using and the correct COM-Port:

![](https://github.com/ManCloud/GBAHD-Shield/blob/634654185879fcbda60d06f37ea7861997ab5249/static/wiki/arduinoide_isp_sketch2.jpg)

now you can click on "Upload" and the Sketch will be uploaded to your Arduino:

![](https://github.com/ManCloud/GBAHD-Shield/blob/634654185879fcbda60d06f37ea7861997ab5249/static/wiki/arduinoide_isp_sketch_upload.jpg)


Now we disconnect the Ardiuno from your computer to connect it with the shield.
![](https://github.com/ManCloud/GBAHD-Shield/blob/634654185879fcbda60d06f37ea7861997ab5249/static/wiki/arduino_nano_pins.jpg)
![](https://github.com/ManCloud/GBAHD-Shield/blob/71cc5400900f17e63070283b6bff39be5c99c64a/static/wiki/icsp.png)

**Don't program the shield while it's inserted in the Spartan Edge Board to prevent damage**

The ISCP Pins from the Nano e.g.:
* D10 = Reset
* D11 = MOSI
* D12 = MISO
* D13 = SCK
* 3,3v = 3,3v
* GND = GND

You can simply use jumper wires from the Arduino onto the Shield ISCP header or use a breadboard.
![](https://github.com/ManCloud/GBAHD-Shield/blob/3e09c12ea7a878daa3fd2b6885c54c415ad23e7c/static/wiki/breadboard_programing.jpg)

Now download the newest TWI-Firmware for the gbaHD-Shield from this GitHub-Repo:


As Board use Arduino Pro or Pro Mini, 3.3v 8 MHz and as Programmer "Arduino as ISP"

![](https://github.com/ManCloud/GBAHD-Shield/blob/3e09c12ea7a878daa3fd2b6885c54c415ad23e7c/static/wiki/arduinoide_shield.jpg)

Now we can Upload the Sketch by using "Sketch -> Upload Using Programmer":

![](https://github.com/ManCloud/GBAHD-Shield/blob/3e09c12ea7a878daa3fd2b6885c54c415ad23e7c/static/wiki/arduinoide_shield_upload_w_programmer.jpg)

** NOTE: When you get errors when you upload it please check your wiring.**

When the upload was successful we have to check the fuses from the Atmega328p. You can use the program "ARVDUDESS" e.g.
As programmer use "Atmel AVR ISP" and the correct COM-Port. As Baud rate use 19200.


![](https://github.com/ManCloud/GBAHD-Shield/blob/3e09c12ea7a878daa3fd2b6885c54c415ad23e7c/static/wiki/avrdude_fuses_w_website.JPG)

WE have to check, that the MSU was read out corretly - for that click on "detect".
After that we read the fuses from the Atmega Chip and set the correct ones from the GitHub.

(These are L: 0xE2 H: 0xD9 E: 0xFF)

Type them in, make sure "Set fuses" is set and klick on Write.