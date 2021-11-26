gmdrec originally shipped with a 3-pin connector (the LCD data pin was not used). This was enough to fool the older recorders, however, for MZ-R909/R910/N1 a new connector is necessary, one which pulls down the LCD data line.

I have designed a universal connector, which can be used for either type of devices. 100k Ohm SMD resistor makes it look like we are using an LCD-equipped remote. Note that when entering the title with the LCD data line pulled down you will not see the letters appear on the main unit screen, the title track will only appear once it has been fully entered on the 'remote'.

![schematic](https://i.imgur.com/Km3TVR9.png)

You will find the PCB file in the hardware directory.

I have also left a pad for the LCD data line should you want to use it for your own project and poke at the display protocol. 

