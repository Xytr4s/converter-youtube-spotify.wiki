# Podcasts and clips

## How videos are classified

| Type | How it's recognized |
|---|---|
| 🎵 **Music** | YouTube "Music" category, `- Topic` or `VEVO` channels |
| 🎙️ **Episode** | Non-music video at least `DURATA_MIN_EPISODIO_MIN` minutes long (default 20) |
| ✂️ **Clip** | Shorter non-music video |

## Music

The title is cleaned up (*"(Official Video)"*, *"[HD]"*, *"Lyrics"*…), split into artist and track at the dash, and searched on Spotify. The result is accepted only if title and artist are similar enough.

## Episodes

1. **The podcast**: if the video description contains an `open.spotify.com/show/…` link, that's used; otherwise Spotify is searched for a podcast whose name resembles the YouTube channel.
2. **The episode**, within that podcast:
   - **same number** (`#324`, `Ep. 45`, `Episode 12`) → certain match;
   - otherwise **title + duration**: YouTube titles often differ from Spotify, but a duration identical to the second within the same podcast is a very strong signal.
3. If that's not enough, a free search across all Spotify episodes.

## Clips

Spotify has no such thing as clips. The program:
1. looks in the **clip's description** for a link to the **full episode** on YouTube (e.g. *"Full episode: youtu.be/…"*);
2. matches that episode on Spotify as above;
3. if the link includes a timestamp (`?t=2712`), it knows **where in the episode the clip starts**.

With `riprendi.bat` on a clip, Spotify starts at *clip start + time already watched*. If the start point is unknown, it starts from the beginning of the episode and tells you so.

With `torna.bat` on an episode that came from a clip, the **full episode** opens on YouTube at the same minute.

Two clips from the same episode → the episode appears **only once** in the Spotify playlist.

## Clips without a link

Many "fan" channels post clips without citing the original episode: automatic matching is impossible then. Use [[collega|Manual-matching]].
