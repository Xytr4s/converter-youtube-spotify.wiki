# Daily use

## 🔄 Update the Spotify playlist — `sync.bat`

Add videos to the YouTube playlist as usual, then double-click `sync.bat` (or let the [[automatic sync|Automatic-sync]] do it).

For each video you'll see:
```
  OK  Artist - Song (Official Video)
      -> Artist - Song
  OK  Podcast Name #141 - Guest
      -> [episodio] #141 Guest - Title on Spotify
  ??  Some video title  (clip, non trovato)
```
`OK` = matched, `??` = not found (*non trovato*). Each sync only adds what's new and **retries** items not found previously (they may have reached Spotify in the meantime).

## ▶️ From YouTube to Spotify — `riprendi.bat`

1. Open **Spotify** on any device (PC or phone).
2. On YouTube, **right-click the video** → **"Copy video URL at current time"**.
3. Double-click **`riprendi.bat`**.

Spotify starts the same track or episode **from where you were**, inside the playlist, so it then continues with the following items. It also works with videos not synced yet (they're looked up on the fly).

## ⏪ From Spotify to YouTube — `torna.bat`

Double-click **`torna.bat`**: Spotify pauses and the matching YouTube video opens **at the same minute**. If the track isn't from the playlist, a YouTube search opens instead.

## 📋 What wasn't found

```
python converter.py mancanti
```
Lists videos with no match, with link and type (*musica* = music / *episodio* = episode / *clip*). To match them by hand: [[Manual matching|Manual-matching]].

## Timing accuracy

The resume point may be off by a few seconds (music videos with intros that the audio version lacks) or a few minutes (episodes with ads inserted differently on Spotify).
