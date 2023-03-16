gmdrec originally shipped with a 3-pin connector (the LCD data pin was not used). This was enough to fool the older recorders, however, for MZ-R909/R910/N1 a new connector is necessary, one which pulls down the LCD data line.

The StemmaQT version has a solder jumper next to the connector. If you wish to use the titler with MZ-R909/R910/N1 you need to bridge it. 

For the latest revision (3) of gmdrec, the pulldown is applied programmatically when needed.

You can use the original version of gmdrec with R909/R910/N1, but you need to replace the remote connector. I have designed a connector with a 100k Ohm SMD resistor which makes it look like we are using an LCD-equipped remote. Note that when entering the title with the LCD data line pulled down you will not see the letters appear on the main unit's screen, the title track will only appear once it has been fully entered.

![schematic](https://i.imgur.com/Km3TVR9.png)

I have also left a pad for the LCD data line should you want to use it for your own project and poke at the display protocol. 

You will find the PCB file in the hardware directory. 
