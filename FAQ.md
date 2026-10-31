# FAQ

**"Errore YouTube (400): Invalid Value".**
The playlist link isn't valid: most likely it's a queue or temporary list (`list=TL…`) or it contains two `list=`. Save the list as a real playlist and use the `…/playlist?list=PL…` link. See [[Installation|Installation]].

**"Errore YouTube (403/404)".**
The playlist is private: make it *Unlisted*. Or the YouTube API isn't enabled in your Google project.

**"Nessun dispositivo Spotify trovato" (no Spotify device found).**
Open Spotify (PC or phone) and try again. If it's open but idle, play and pause any track.

**`riprendi` fails with "Premium required".**
Controlling playback through the API requires Spotify Premium. Copying the playlist works without it.

**The matched track is the wrong one.**
It happens with remixes, live versions and covers. Use `collega` with the correct Spotify link: see [[Manual matching|Manual-matching]].

**A podcast episode isn't found.**
Not every YouTube podcast is also on Spotify. If it is, try `collega` with the episode's Spotify link. For podcasts with a huge back catalog, only the latest ~300 episodes are checked.

**The notification doesn't appear.**
Check the Action Center (Win + A). See [[Automatic sync|Automatic-sync]].

**I have to authorize Spotify again.**
Rare (e.g. after a password change). The browser opens by itself: click **Agree**. If something gets stuck, delete `.spotify_token` and run `sync.bat` again.

**I want to start from scratch.**
Delete `stato.json` (the matches) and the playlist on Spotify: it will be recreated on the next sync.

**Is it safe? Where do my keys go?**
They stay only in your `.env` and `.spotify_token`, on your PC. The program only talks to the official YouTube and Spotify APIs. Never share those two files.
