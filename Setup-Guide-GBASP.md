Before you start to disassamble your OGBA make sure it can run games! If you had a broken screen make sure you get sound from the gba booting and from a game running.

We start with preparing the OGBA for the installation. There are optional and required steps:

* remove the crystal from the SP Motherboard with hot air e.g., since the Spartan generates the clock signal for the OBGA (required)

You can heat up the legs on the side with a soldering iron and gently remove the crystal. Take care not to remove surrounding components.
On some crystals you can take the lid of and remove the components from the inside.
![](https://github.com/ManCloud/GBAHD-Shield/blob/9b2a449fd0c93477931a09d4604e92aa468dccc5/static/wiki/sp_clock_removed.jpg)
* desolder the L + R Trigger button (required when using the 3d printed Case from jotheripper, otherwise optional / not needed)
![](https://github.com/ManCloud/GBAHD-Shield/blob/9b2a449fd0c93477931a09d4604e92aa468dccc5/static/wiki/sp_l_r_removed.jpg)
* desolder the charging port with hot air e.g.(required when using the 3d printed Case from jotheripper, otherwise optional / not needed)
![](https://github.com/ManCloud/GBAHD-Shield/blob/f77a1f85b0cdf958e457c0a3c7032e61dc9f0ef6/static/wiki/case_sp/sp_charging-port-removed.jpg)
* you can desolder the volume-slider with hot air e.g. or cut the plastic slider flush with the board.(required when using the 3d printed Case from jotheripper, otherwise optional / not needed)
![](https://github.com/ManCloud/GBAHD-Shield/blob/f77a1f85b0cdf958e457c0a3c7032e61dc9f0ef6/static/wiki/case_sp/sp_volumeslider_removed.jpg)
* when you choose to desolder it you need to bridge pin 1 and 2 to get full audio volume.
![](https://github.com/gbaHD/GBAHD-Shield/blob/a97da8384033e9c850f1630112b39c3c90ea4957/static/wiki/sp_audiobridge2.jpg)
* bridge these pins on the chargingport to enable 3.5mm audio output(required when using the 3d printed Case from jotheripper, otherwise optional / not needed)
![](https://github.com/ManCloud/GBAHD-Shield/blob/e744ee03ae18b033ddf7c8d22f249761ef528d8b/static/wiki/enable_35mm_sound_sp.jpg)
* ALTERNATIVE: bridge the P35-Testpoint to GND to enable the 3.5mm audio output(required when using the 3d printed Case from jotheripper, otherwise optional / not needed)
![](https://github.com/ManCloud/GBAHD-Shield/blob/634654185879fcbda60d06f37ea7861997ab5249/static/wiki/case_sp/p35-gnd-audio.jpg)
* optional but recommended: get an Power-Cleaner Board:
![](https://github.com/ManCloud/GBAHD-Shield/blob/50c71a9cefbded3aac489179471b33487fdef572/static/wiki/case_sp/sp_power-cleaner.jpg)
* After preparing the GPA SP we fix the hookup board with doublesided tape and start soldering the TP-Points to the hookup Board
![](https://github.com/ManCloud/GBAHD-Shield/blob/9b2a449fd0c93477931a09d4604e92aa468dccc5/static/wiki/sp_hookupboard.jpg)
![](https://github.com/ManCloud/GBAHD-Shield/blob/af1ffc471813fe70e72707094f20b52e1dbae0b1/static/wiki/sp_tp-points-marks.jpg)
![](https://github.com/ManCloud/GBAHD-Shield/blob/9b2a449fd0c93477931a09d4604e92aa468dccc5/static/breakout_SP.png)
![](https://github.com/ManCloud/GBAHD-Shield/blob/9b2a449fd0c93477931a09d4604e92aa468dccc5/static/wiki/sp_soldered.jpg)

When everything is hooked up you can connect the hookup board and the displayribbon with the flex cable with the Shield

**Make sure the contacts on the SP-Flex-Side display connector point upwards, while the Hookupboard-Flex ribbons blue tab faces up**
![](https://github.com/ManCloud/GBAHD-Shield/blob/1525340b69f3474e08db3bbcf215810a973c4153/static/wiki/sp_flex-ori.jpg)

On the Shield-Side the blue tabs faces up all the time
![](https://github.com/ManCloud/GBAHD-Shield/blob/1525340b69f3474e08db3bbcf215810a973c4153/static/wiki/shield_flex-ori.jpg)



Now you just have to set the PowerJumper on the Shield:
![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/shield_power_jumpers.jpg)

After that put the shield onto the Spartan Board and start it up - you should get display output, sound and should be able to control the game with a snes controller

# Revision specific Mods (not needed anymore with the newest shield revision)
- AGS-CPU-30 - 1K Resistor between Bat- and Bat+
![](https://github.com/ManCloud/GBAHD-Shield/blob/27177f57f905afb5b175c6ebfbd617c38582f9a0/static/wiki/GBA-SP-C-AGS-CPU-30.jpeg)

- AGT-ECPU-01 - CK1 is not present on this Board (let me know if you find it ;) )
Use one of the Clock-Pads from the other Board-Side:

![](https://github.com/ManCloud/GBAHD-Shield/blob/1d87af053073d856d89c73a0bd791e915e3018b7/static/wiki/GBA_HD_2.jpg)


