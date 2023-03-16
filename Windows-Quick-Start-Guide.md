## Download software

Download and install:
1. foobar2000: https://www.foobar2000.org/getfile/foobar2000_v1.6.16.exe
2. a plugin for foobar2000: https://github.com/hyperblast/beefweb/releases/download/v0.5/foo_beefweb-0.5.fb2k-component
3. gmdrec: https://github.com/fijam/gmdrec/releases/latest/download/gmdrec-setup.exe

## Adjust calibration

If you have the second or third revision of the hardware you can skip this section - the calibration data is saved on the device.

If you have the original revision of gmdrec you need to enter the calibration data from the calibration card manually.

This data is saved in `settings.conf` file in gmdrec installation folder (by default: `C:\Program Files (x86)\gmdrec\settings.conf`). Gmdrec versions from 0.5 onward will _not_ overwrite this file on installation.

> The digital potentiometers are not created equal. In fact, they come from the factory with a +/- 20% tolerance. That means some parts go all the way up to 60k Ohm while others can only do 40k. Therefore each device is calibrated to make sure it hits the target values.

## Recording a new disc

1. Launch Foobar2000 and create the playlist you want to record. 
2. Connect an audio cable (mini-jack or toslink) between your PC and the Sony recorder.
3. Connect the USB titler to your PC and the remote connector on the Sony recorder.  
4. Launch gmdrec and click `Start`. 

## Labeling an existing disc

1. Launch Foobar2000 and create the playlist you want to label. **The number of items on the playlist must match the number of tracks on the MD.**
2. Connect the USB titler to your PC and the remote connector on the Sony recorder.
3. Play and pause the first track.
4. Launch gmdrec and select `label mode`. Click `Start`.

## Tips and hints

* To avoid accidentally recording system sounds you can use the WASAPI plugin https://www.foobar2000.org/components/view/foo_out_wasapi

* Make sure the 'Phrase Book' on the recorder is empty

