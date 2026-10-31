# Uso quotidiano

## 🔄 Aggiornare la playlist Spotify — `sync.bat`

Aggiungi video alla playlist YouTube come al solito, poi doppio clic su `sync.bat` (o lascia fare al [[sync automatico|Sync-automatico]]).

Per ogni video vedrai:
```
  OK  Artista - Canzone (Official Video)
      -> Artista - Canzone
  OK  Nome Podcast #141 - Ospite
      -> [episodio] #141 Ospite - Titolo su Spotify
  ??  Titolo di un video  (clip, non trovato)
```
Ogni sync aggiunge solo le novità e **riprova** quelli non trovati le volte precedenti (magari nel frattempo sono arrivati su Spotify).

## ▶️ Da YouTube a Spotify — `riprendi.bat`

1. Apri **Spotify** su un dispositivo qualsiasi (PC o telefono).
2. Su YouTube, **tasto destro sul video** → **"Copia URL del video all'ora corrente"**.
3. Doppio clic su **`riprendi.bat`**.

Spotify parte con lo stesso brano o episodio **dal punto in cui eri**, dentro la playlist, quindi poi prosegue con gli elementi successivi. Funziona anche con video non ancora sincronizzati (li cerca al volo).

## ⏪ Da Spotify a YouTube — `torna.bat`

Doppio clic su **`torna.bat`**: Spotify va in pausa e si apre il video corrispondente su YouTube **allo stesso minuto**. Se il brano non viene dalla playlist, si apre una ricerca su YouTube.

## 📋 Cosa non è stato trovato

```
python converter.py mancanti
```
Elenca i video senza corrispondenza, con link e tipo (musica / episodio / clip). Per abbinarli a mano: [[Abbinamenti manuali|Abbinamenti-manuali]].

## Precisione del minuto

Il punto di ripresa può differire di qualche secondo (videoclip con intro diverse dalla versione audio) o di qualche minuto (episodi con pubblicità inserite in modo diverso su Spotify).
