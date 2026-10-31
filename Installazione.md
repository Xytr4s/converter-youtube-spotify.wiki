# Installazione e chiavi API

Servono circa 10 minuti, una volta sola.

## 1. Scarica il programma

Su GitHub: **Code → Download ZIP** ed estrai in una cartella. Oppure:
```
git clone https://github.com/Xytr4s/converter-youtube-spotify.git
```
Poi, in PowerShell nella cartella:
```
pip install -r requirements.txt
```

## 2. Chiave YouTube

1. Vai su [console.cloud.google.com](https://console.cloud.google.com) e accedi.
2. In alto *Seleziona progetto* → **Nuovo progetto** → un nome qualsiasi → Crea.
3. Nella barra di ricerca scrivi **YouTube Data API v3** → **Abilita**.
4. Menu → *API e servizi* → **Credenziali** → **+ Crea credenziali** → **Chiave API**.
5. Copia la chiave.

È gratuita: il programma usa pochissime "unità" della quota giornaliera.

## 3. App Spotify

1. Vai su [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard) e accedi.
2. **Create app**:
   - nome e descrizione a piacere;
   - **Redirect URI**: `http://127.0.0.1:8888/callback` → **Add**;
   - spunta **Web API** → **Save**.
3. Apri l'app → **Settings** → copia **Client ID** e (con *View client secret*) **Client Secret**.

## 4. La playlist YouTube

Deve essere una **playlist salvata** (link con un solo `list=PL…`), **Pubblica** o **Non in elenco**.

> ⚠️ La "coda" di YouTube e le liste temporanee (link con `list=TL…`) non sono leggibili dai programmi esterni. Salvale prima come playlist: nel pannello della lista → **Salva** → *Crea nuova playlist*.

## 5. Il file `.env`

Copia `.env.example` in `.env` e compila:

```
YOUTUBE_API_KEY=la-tua-chiave
YOUTUBE_PLAYLIST=https://www.youtube.com/playlist?list=PL...
SPOTIFY_CLIENT_ID=...
SPOTIFY_CLIENT_SECRET=...
SPOTIFY_REDIRECT_URI=http://127.0.0.1:8888/callback
SPOTIFY_PLAYLIST_NAME=Da YouTube
SPOTIFY_MARKET=IT
DURATA_MIN_EPISODIO_MIN=20
```

Niente virgolette né spazi dopo `=`. **Non condividere mai questo file**: contiene le tue chiavi (è già escluso da git).

## 6. Primo avvio

Doppio clic su **`sync.bat`**. La prima volta si apre il browser: accedi a Spotify e premi **Accetta**. L'accesso viene ricordato in `.spotify_token`.

Il programma crea su Spotify la playlist *"Da YouTube"* (privata) e la riempie.
