# Domande frequenti

**"Errore YouTube (400): Invalid Value".**
Il link della playlist non è valido: probabilmente è una coda o lista temporanea (`list=TL…`) o contiene due `list=`. Salva la lista come playlist vera e usa il link `…/playlist?list=PL…`. Vedi [[Installazione|Installazione]].

**"Errore YouTube (403/404)".**
La playlist è privata: rendila *Non in elenco*. Oppure la API YouTube non è abilitata nel progetto Google.

**"Nessun dispositivo Spotify trovato".**
Apri Spotify (PC o telefono) e riprova. Se è aperto ma inattivo, fai partire e fermare un brano qualsiasi.

**`riprendi` dà errore "Premium required".**
Il controllo della riproduzione tramite API richiede Spotify Premium. La copia della playlist funziona anche senza.

**Il brano trovato è quello sbagliato.**
Succede con remix, live e cover. Usa `collega` con il link Spotify giusto: vedi [[Abbinamenti manuali|Abbinamenti-manuali]].

**Un episodio di podcast non viene trovato.**
Non tutti i podcast di YouTube sono anche su Spotify. Se c'è, prova `collega` con il link Spotify dell'episodio. Per podcast con moltissimi episodi, vengono controllati gli ultimi ~300.

**La notifica non compare.**
Guarda nel Centro notifiche (Win + A). Vedi [[Sync automatico|Sync-automatico]].

**Devo riautorizzare Spotify.**
Succede raramente (es. cambio password). Si apre il browser da solo: premi **Accetta**. Se qualcosa si incastra, cancella `.spotify_token` e rilancia `sync.bat`.

**Voglio ricominciare da zero.**
Cancella `stato.json` (abbinamenti) e la playlist su Spotify: al prossimo sync verrà ricreata.

**È sicuro? Dove finiscono le mie chiavi?**
Restano solo nel tuo `.env` e `.spotify_token`, sul tuo PC. Il programma parla solo con le API ufficiali di YouTube e Spotify. Non condividere mai quei due file.
