# Manual matching — `collega`

When a video isn't found (typically a clip with no link to the episode), you can match it by hand with the `collega` (*link*) command.

## With the YouTube link of the full episode (recommended)

1. Find the full episode the clip comes from on YouTube.
2. Seek to where the clip begins.
3. Right-click → **"Copy video URL at current time"**.
4. In PowerShell, in the program folder:
   ```
   python converter.py collega <clip link> <episode link with ?t=>
   ```

The program finds the episode on Spotify and remembers that the clip starts at that minute.

## With a Spotify link

If you already know the episode (or track) on Spotify: *Share → Copy link*, then:
```
python converter.py collega <clip link> https://open.spotify.com/episode/... 45:10
```
The third (optional) value is where the clip starts within the episode (`mm:ss` or `h:mm:ss`).

It also works for tracks: `https://open.spotify.com/track/...`.

## After linking

- The episode/track is added to the Spotify playlist (if not already there).
- `riprendi.bat` on that clip takes you to the right spot.
- Manual matches are never changed by later syncs.
