![obraz](https://github.com/user-attachments/assets/9a3760fc-8ea6-4abb-bdf1-94a3e48add3c)

### Required arguments

**label**  
This describes how the tracks should be labelled. %artist% and %title% are substituted with track metadata as seen by foobar (for example, from the ID3v2 tags).

The list of available fields can be found here: https://wiki.hydrogenaudio.org/index.php?title=Foobar2000:Title_Formatting_Reference#Remapped_metadata_fields  

**recorder**  
Here is where you select your recorder model. There are three groups of devices, and each of these can be either the Japanese variant or the export variant (more on that below):

`R55/R37` - the earliest supported devices, anything released before is not supported  
`R70 through N707` - this covers the majority of supported models including:  MZ-R70, MZ-R90, MZ-R91, MZ-R700, MZ-R701, MZ-R900 and MZ-N707  
`R909/R910/N1` - the last supported devices, anything released later is not supported (most of these would support NetMD anyway)  

If your device was imported from Japan it is probably running Japanese firmware. If you can select characters from the [katakana](https://en.wikipedia.org/wiki/Katakana) script when manually labeling a track you should choose the `JPN` variant for your device. 

Some of the devices were submitted by the community members, since I only own a couple of these. If you have a device that is not on the list feel free to open a new issue.

### Optional arguments

As the name of this section implies the arguments listed below are optional.

**disc_title**  
If you want to add a title for the whole disc you can input it here. Note that metadata fields currently _do not_ work here. [#31](../issues/31)

**lang_code**  
By default, gmdrec will attempt to transliterate non-latin scripts. As some languages share the same characters (e.g. Japanese and Chinese) you can specify a [two-letter language code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) to make it more accurate.

**label_mode**  
Optionally, you can use gmdrec to label a disc which has been already recorded. Make sure the number of items on the playlist equals the number of tracks on the MD and set the recorder to the first track to be labelled. If you select ERASE, old track names will be deleted before labeling. You can also [label from a file by creating a dummy playlist](https://github.com/fijam/gmdrec/wiki/Label-from-a-file).

**no_tmarks**  
By default, gmdrec will insert a Track Mark at the end of every track. If there is a period of silence between the tracks the recorder itself will enter another, resulting in duplicates. This option adds 2 seconds of silence between each track and adding track marks is left to the recorder. Recommended for R909/R910/N1.