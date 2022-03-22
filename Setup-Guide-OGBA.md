Before you start to disassamble your OGBA make sure it can run games! If you had a broken screen make sure you get sound from the gba booting and from a game running.

We start with preparing the OGBA for the installation. There are optional and required steps:

* remove the crystal from the OGBA Motherboard, since the Spartan generates the clock signal for the OBGA (required)
![RemoveXTAL](https://github.com/ManCloud/GBAHD-Shield/blob/70e5c19cfad0b0e27b5a76708f956da42233bf67/static/wiki/xtal.jpg)
* desolder the L + R Trigger button (required when using the 3d printed Case from jotheripper, otherwise optional / not needed)
![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/ogba_l-r-button.jpg)
* desolder the power-button and bridge the the pins to have it power on the whole time (optional)
![](https://github.com/ManCloud/GBAHD-Shield/blob/17c3bf1b3fb3eebb81f3fcab2655593934c8b302/static/wiki/ogba_fixed-power.jpg)
* bridge the pins on the sound wheel to have it on 100% all the time (optional with the newest case-design)
![fixed_volume](https://github.com/ManCloud/GBAHD-Shield/blob/70e5c19cfad0b0e27b5a76708f956da42233bf67/static/wiki/ogba_volume_fixed.jpg)
* recap the OGBA (optional)

* After preparing the ogba we fix the hookup board with doublesided tape onto the CPU and start soldering the TP-Points to the hookup Board
![](https://github.com/ManCloud/GBAHD-Shield/blob/17c3bf1b3fb3eebb81f3fcab2655593934c8b302/static/wiki/obga_hookup_closeup.jpg)
![](https://github.com/ManCloud/GBAHD-Shield/blob/17c3bf1b3fb3eebb81f3fcab2655593934c8b302/static/wiki/ogba_testpoints.jpg)
![](https://github.com/ManCloud/GBAHD-Shield/blob/9b2a449fd0c93477931a09d4604e92aa468dccc5/static/breakout.png)



When everything is hooked up you can connect the hookup board and the displayribbon with the flex cable with the Shield
![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/ogba_with_spartan_and_shield.jpg)

**Make sure the contacts on the OGBA-Flex-Side points upwards!**
![](https://github.com/ManCloud/GBAHD-Shield/blob/1525340b69f3474e08db3bbcf215810a973c4153/static/wiki/ogba_flex-ori.jpg)

On the Shield-Side the blue tabs faces up all the time
![](https://github.com/ManCloud/GBAHD-Shield/blob/1525340b69f3474e08db3bbcf215810a973c4153/static/wiki/shield_flex-ori.jpg)

Now you just have to set the PowerJumper on the Shield:
![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/shield_power_jumpers.jpg)

After that put the shield onto the Spartan Board and start it up - you should get display output, sound and should be able to control the game with a snes controller
![](https://github.com/ManCloud/GBAHD-Shield/blob/cc830ae1931fbd4a9b2e3a5be9257601f796c416/static/wiki/ogba_with_spartan_and_shield_1.jpg)

# Revision specific Mods (with the newest Shield-Revision not needed anymore):
- AGB-CPU-03 - 2.2K Resistor in the clock-line, when the Power-Switch has been removed bridge the Off-Pins and solder the VCC-Pin directly:
![](https://github.com/ManCloud/GBAHD-Shield/blob/713e92f47252d0559d5ac367f946a14a4a73bd60/static/wiki/agb-cpu-03_fixes.jpg)
![](https://github.com/ManCloud/GBAHD-Shield/blob/713e92f47252d0559d5ac367f946a14a4a73bd60/static/wiki/agb_cpu_03_clock-res.jpg)
![](https://github.com/ManCloud/GBAHD-Shield/blob/713e92f47252d0559d5ac367f946a14a4a73bd60/static/wiki/agb-cpu-03_power.jpg)
* Solder a 2.2KOhm resistor between Bat- and Bat+ - The OGBA needs to de energize tself when turning off.
![](https://github.com/ManCloud/GBAHD-Shield/blob/cb96a0c907a5dbd0d695125e50a403333f6d2a9c/static/wiki/ogba_resistor_bat.JPG)