# 🎧 YouTube → Spotify Converter

Welcome to the **YouTube → Spotify Converter** wiki.

The program does two things:

1. **Copies a YouTube playlist to Spotify** and keeps it up to date: music tracks, **podcast episodes** and **podcast clips** (tracing them back to the full episode).
2. **Lets you switch between the two platforms at the same minute**: watching a podcast on YouTube on your PC? One double-click and you keep listening on Spotify, on your phone, from the same spot. And the other way round.

> Program messages are available in English and Italian: set `LINGUA=en` in `.env` (see [[Installation|Installation]]). Examples in this wiki use English.

## At a glance

| | |
|---|---|
| 🔄 `sync.bat` | Brings new videos from the YouTube playlist to Spotify |
| ▶️ `riprendi.bat` *(resume)* | From YouTube to Spotify, same minute |
| ⏪ `torna.bat` *(go back)* | From Spotify to YouTube, same minute |
| ⏰ Automatic sync | Every hour, silently, with a notification if something isn't found |

## Wiki pages

1. [[Installation and API keys|Installation]]
2. [[Daily use|Daily-use]]
3. [[Podcasts and clips|Podcasts-and-clips]]
4. [[Manual matching (collega)|Manual-matching]]
5. [[Automatic sync and notifications|Automatic-sync]]
6. [[FAQ|FAQ]]

## Requirements

- Windows with Python 3.10+
- A **public** or **unlisted** YouTube playlist
- A Spotify account (starting playback with `riprendi`/`torna` requires **Premium**)
