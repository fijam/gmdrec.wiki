# I'm using an older version of Windows and the app does not launch

Make sure you have https://www.microsoft.com/en-us/download/details.aspx?id=48145 installed

# The characters being entered are all garbled up

## Contacts
If the copper pads look dirty you can easily clean them with a pencil eraser.

## Calibration
For the original gmdrec:

Make sure that the calibration values in `settings.conf` (default location: `C:\Program Files (x86)\gmdrec\settings.conf`) match the calibration card you received with the device. This file can be overwritten when you install a new version of the software so you may need to enter them again. If you lost the card, get in touch with me.

For gmdrec revision 2 & 3:

The calibration data are already saved in the memory of the device. Should you accidentally delete them (not easy to do but it has happened before) please reach out - I have a list of all the calibration data for every device.

## Phrase book
Entries in the phrase book will mess up character entry and can't be easily accounted for. It is recommended to clear the phrase book entirely.

## Firmware revisions
Devices of the same model may have different firmware versions. For example, my oldest MZ-R90 has firmware version 1.3 while the newest one is at 1.8. 

Unlike in many modern devices, the firmware is not really upgradable barring a mainboard replacement. Little is known about the changes between the revisions as there are no changelogs available. Supposedly they increased the compatibility with new MD discs but crucially for gmdrec there may be some differences related to character entry. 

So far I have only noticed one such difference between early and late versions of the Japanese firmware for MZ-R90. 

You can tell the difference by entering the following letters as a track name:

Early firmware: 

*  `a ` if you press `Pause`, next letter would be `a`
*  `a:` if you press `Pause`, next letter would be `ア`

Late firmware:

* `a ` if you press `Pause`, next letter would be `a`
* `a:` if you press `Pause`, next letter would be `a`

Gmdrec currently assumes the behaviour of the late firmware. If you are having problems with an early firmware device, please open an issue over at https://github.com/fijam/gmdrec/issues


