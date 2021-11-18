_**Beta feature**_

## Initial setup

In order to use the Spotify Web API you need to first log in to https://developer.spotify.com/dashboard/ and create a new app.

Then, click on `Show Client Secret` and copy and paste your Client ID and Client Secret to `settings.conf`.

Still in the app dashboard, click on `Edit Settings`, then add a new Redirect URI: `http://localhost:8080` and click `Save`.


## Recording and labeling

In order to record and label from Spotify you need to first create a playlist. Once it is done, right click on the name of the playlist, select `Share` and _while holding Left Alt_ click `Copy Spotify URI`.

Now, go to https://open.spotify.com and play and pause a track. This will set your PC as the 'active device'. 

Finally, launch gmdrec and paste the URI into the `spotify playlist URI` field. Click `Start`.


Note that labeling as you record requires a Premium Spotify account in order to control playback remotely. Instead, I recommend recording the playlist manually first then using `label_mode` to add track names which works with a free account too.