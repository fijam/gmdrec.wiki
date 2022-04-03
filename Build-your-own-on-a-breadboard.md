You can easily build your own device on a breadboard with just a handful of components.

You are going to need:
* MCP2221A in a DIP package
* micro USB breakout (for example https://www.pololu.com/product/2586)
* Analog Devices AD5245BRJZ50 DigiPot (pin-for-pin equivalent Onsemi CAT5171TBI-50GT3)
* SOT23-8 to DIP-8 adapter
* two 3.3k Ohm resistors (4.7k or 5.6k are also fine)
* one 10uF capacitor
* one 1uF capacitor
* one 0.1uF capacitor
* a remote connector
* a breadboard and some jumper wires

Follow the schematic here https://github.com/fijam/gmdrec/blob/main/hardware/schematics.pdf

Please note that you will need to solder the DigiPot to the DIP adapter, which may be tricky considering how small this part is. Alternatively, you can use a different 50k Ohm digital potentiometer but you will need to implement it in software yourself!

Assemble the circuit as follows:

![breadboard-pic](https://i.imgur.com/cR5ICaw.jpg)

You can make your own remote connector by etching the provided PCB file (see https://github.com/fijam/gmdrec/wiki/Remote-connectors) or as a last resort, sacrificing a (hopefully broken) remote.