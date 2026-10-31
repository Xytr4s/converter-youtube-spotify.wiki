# Abbinamenti manuali — `collega`

Quando un video non viene trovato (tipicamente una clip senza link all'episodio), puoi abbinarlo a mano.

## Con il link YouTube dell'episodio intero (consigliato)

1. Trova su YouTube l'episodio intero da cui viene la clip.
2. Portati al punto in cui inizia la clip.
3. Tasto destro → **"Copia URL del video all'ora corrente"**.
4. In PowerShell, nella cartella del programma:
   ```
   python converter.py collega <link della clip> <link dell'episodio con ?t=>
   ```

Il programma trova l'episodio su Spotify e ricorda che la clip inizia a quel minuto.

## Con il link Spotify

Se conosci già l'episodio (o il brano) su Spotify: *Condividi → Copia link*, poi:
```
python converter.py collega <link della clip> https://open.spotify.com/episode/... 45:10
```
Il terzo valore (facoltativo) è il minuto d'inizio della clip nell'episodio (`mm:ss` o `h:mm:ss`).

Funziona anche per i brani: `https://open.spotify.com/track/...`.

## Dopo il collegamento

- L'episodio/brano viene aggiunto alla playlist Spotify (se non c'è già).
- `riprendi.bat` su quella clip ti porta al punto giusto.
- L'abbinamento manuale non viene più modificato dai sync successivi.
