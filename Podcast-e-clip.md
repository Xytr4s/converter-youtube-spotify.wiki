# Podcast e clip

## Come vengono classificati i video

| Tipo | Come lo riconosce |
|---|---|
| 🎵 **Musica** | Categoria "Musica" di YouTube, canali `- Topic` o `VEVO` |
| 🎙️ **Episodio** | Video non musicale lungo almeno `DURATA_MIN_EPISODIO_MIN` minuti (default 20) |
| ✂️ **Clip** | Video non musicale più corto |

## Musica

Il titolo viene ripulito (*"(Official Video)"*, *"[HD]"*, *"Lyrics"*…), diviso in artista e brano sul trattino, e cercato su Spotify. Il risultato viene accettato solo se nome e artista sono abbastanza simili.

## Episodi

1. **Il podcast**: se nella descrizione del video c'è un link `open.spotify.com/show/…` viene usato quello; altrimenti si cerca su Spotify un podcast con nome simile al canale YouTube.
2. **L'episodio**, dentro quel podcast:
   - **stesso numero** (`#324`, `Ep. 45`, `Puntata 12`) → abbinamento sicuro;
   - altrimenti **titolo + durata**: su YouTube i titoli sono spesso diversi da Spotify, ma una durata identica al secondo nello stesso podcast è un indizio fortissimo.
3. Se non basta, ricerca libera tra tutti gli episodi di Spotify.

## Clip

Su Spotify le clip non esistono. Il programma:
1. cerca nella **descrizione della clip** il link all'**episodio intero** su YouTube (es. *"Full episode: youtu.be/…"*);
2. abbina quell'episodio a Spotify come sopra;
3. se il link contiene il minutaggio (`?t=2712`), sa **in che punto dell'episodio inizia la clip**.

Con `riprendi.bat` su una clip, Spotify parte da *inizio della clip + tempo già visto*. Se il punto d'inizio non è noto, parte dall'inizio dell'episodio e te lo dice.

Con `torna.bat` su un episodio arrivato da una clip, si apre l'**episodio intero** su YouTube allo stesso minuto.

Due clip dello stesso episodio → nella playlist Spotify l'episodio compare **una sola volta**.

## Clip senza link

Molti canali di "fan" pubblicano clip senza citare l'episodio originale: in quel caso l'abbinamento automatico è impossibile. Usa [[collega|Abbinamenti-manuali]].
