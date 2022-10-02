This page explains how to use `label_mode` with an arbitrary list of track names.

>Note that the MD you want to label **must already have track marks** separating the individual tracks.

First, create a dummy m3u8 playlist in a Notepad. The playlist begins with a '#' character followed by a list of tracks. For example:

```
#
Syberia OST - The Hymn Of Vahgen.flac
Syberia OST - Forgotten Train.flac
Syberia OST - Kate Walker.flac
Syberia OST - The Brown Shadow.flac
Syberia OST - Rising For Adventure.flac
Syberia OST - Dana Roze.flac
Syberia OST - Search In The Dark.flac
Syberia OST - Dawn.flac
Syberia OST - In My Steps.flac
```

The file extension does not matter, as the files don't really exist. 

In the Notepad Save dialog, change `Save as type` to `All files (*.*)` then save the playlist as `playlist.m3u8` with UTF-8 encoding.

Then, open that playlist in Foobar2000. 

Finally, launch gmdrec. In `Format of track labels` put only `%title%`. Then switch `label_mode` to `ON` and you are good to go!

