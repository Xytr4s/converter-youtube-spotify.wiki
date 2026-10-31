# Installation and API keys

About 10 minutes, one time only.

## 1. Download the program

On GitHub: **Code → Download ZIP** and extract it to a folder. Or:
```
git clone https://github.com/Xytr4s/converter-youtube-spotify.git
```
Then, in PowerShell inside the folder:
```
pip install -r requirements.txt
```

## 2. YouTube key

1. Go to [console.cloud.google.com](https://console.cloud.google.com) and sign in.
2. At the top, *Select project* → **New project** → any name → Create.
3. In the search bar type **YouTube Data API v3** → **Enable**.
4. Menu → *APIs & Services* → **Credentials** → **+ Create credentials** → **API key**.
5. Copy the key.

It's free: the program uses very few "units" of the daily quota.

## 3. Spotify app

1. Go to [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard) and sign in.
2. **Create app**:
   - any name and description;
   - **Redirect URI**: `http://127.0.0.1:8888/callback` → **Add**;
   - tick **Web API** → **Save**.
3. Open the app → **Settings** → copy the **Client ID** and (with *View client secret*) the **Client Secret**.

## 4. The YouTube playlist

It must be a **saved playlist** (a link with a single `list=PL…`), **Public** or **Unlisted**.

> ⚠️ YouTube's "queue" and temporary lists (links with `list=TL…`) can't be read by external programs. Save them as a playlist first: in the list panel → **Save** → *Create new playlist*.

## 5. The `.env` file

Copy `.env.example` to `.env` and fill it in:

```
YOUTUBE_API_KEY=your-key
YOUTUBE_PLAYLIST=https://www.youtube.com/playlist?list=PL...
SPOTIFY_CLIENT_ID=...
SPOTIFY_CLIENT_SECRET=...
SPOTIFY_REDIRECT_URI=http://127.0.0.1:8888/callback
SPOTIFY_PLAYLIST_NAME=From YouTube
SPOTIFY_MARKET=US
DURATA_MIN_EPISODIO_MIN=20
LINGUA=en
```

No quotes and no spaces after `=`. `SPOTIFY_MARKET` is your account's country code. `DURATA_MIN_EPISODIO_MIN` is the minimum length (minutes) for a non-music video to count as a full episode. `LINGUA` sets the message language: `en` (English) or `it` (Italian, the default).

**Never share this file**: it holds your keys (it's already excluded from git).

## 6. First run

Double-click **`sync.bat`**. The first time a browser opens: sign in to Spotify and click **Agree**. Access is remembered in `.spotify_token`.

The program creates a private Spotify playlist (named by `SPOTIFY_PLAYLIST_NAME`) and fills it.
