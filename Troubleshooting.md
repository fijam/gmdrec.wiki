# I'm using an older version of Windows and the app does not launch

Make sure you have https://www.microsoft.com/en-us/download/details.aspx?id=48145 installed

# The characters being entered are all garbled up

## Contacts
If the copper pads look dirty you can easily clean them with a pencil eraser.

## Calibration
Make sure that the calibration values in `settings.conf` (default location: `C:\Program Files (x86)\gmdrec\settings.conf`) match the calibration card you received with the device. This file can be overwritten when you install a new version of the software so you may need to enter them again. If you lost the card, get in touch with me.

## Phrase book
Entries in the phrase book will mess up character entry and can't be easily accounted for. It is recommend to clear the phrase book first.

## Firmware revisions
Devices of the same model may have different firmware versions. For example, my earliest MZ-R90 has firmware version 1.3 while the newest one is at 1.8. 

Little is known about the changes between the revisions as there is no changelog available. Supposedly they increased the compatibility with new MD blanks but crucially for gmdrec there may be some differences in character entry. Unlike in many modern devices, the firmware is not really upgradable barring a whole mainboard replacement.

I have only noticed one such difference so far between early and late versions of the Japanese firmware for MZ-R90. 

You can tell the difference by entering the following letters as a track name:

Early firmware: 

*  `a ` if you press `Pause`, next letter would be `a`
*  `a:` if you press `Pause`, next letter would be `ア`

~~in this case select `R55 through R900 JPN early FW` from the drop-down menu~~

This corner case had been removed in a recent refactor. If you are affected by this, please drop me a line.

Late firmware:

* `a ` if you press `Pause`, next letter would be `a`
* `a:` if you press `Pause`, next letter would be `a`

in this case select `R70 through N707 JPN` from the drop-down menu