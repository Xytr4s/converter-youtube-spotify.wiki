# Sync automatico e notifiche

## Attivarlo (ogni ora)

Apri PowerShell **nella cartella del programma** e incolla (tasto destro per incollare):

```powershell
$dir = (Get-Location).Path
$a = New-ScheduledTaskAction -Execute (Get-Command pythonw).Source -Argument "`"$dir\converter.py`" auto" -WorkingDirectory $dir
$t = New-ScheduledTaskTrigger -Once -At (Get-Date).AddMinutes(1) -RepetitionInterval (New-TimeSpan -Hours 1)
$s = New-ScheduledTaskSettingsSet -StartWhenAvailable -AllowStartIfOnBatteries -MultipleInstances IgnoreNew
Register-ScheduledTask -TaskName "Converter YouTube-Spotify" -Action $a -Trigger $t -Settings $s
```

- Gira ogni ora **senza aprire finestre** (usa `pythonw`).
- Se il PC era spento all'ora prevista, recupera appena lo riaccendi.
- Funziona mentre sei connesso a Windows.

## Il log

Ogni giro viene annotato in **`sync.log`**:
```
=== 2026-10-31 15:16 ===
  OK  ...
  ??  ...  (clip, non trovato)
Fatto: 1 elementi aggiunti alla playlist Spotify.
```
Oltre 1 MB viene rinominato `sync.old.log` e si riparte da capo.

## Notifiche

Quando un video **nuovo** non viene trovato, compare una notifica di Windows (*"2 video non trovati su Spotify"*, con i titoli). Ogni video viene notificato **una sola volta**, non a ogni giro.

Se non vedi le notifiche a schermo:
- guarda nel **Centro notifiche** (Win + A): arrivano come *Windows PowerShell*;
- l'**Assistente notifiche** (o un'app a schermo intero) le nasconde: *Impostazioni → Sistema → Assistente notifiche*.

## Gestirlo

- Pausa: *Utilità di pianificazione → Libreria → "Converter YouTube-Spotify"* → tasto destro → **Disabilita**.
- Rimuoverlo:
  ```
  Unregister-ScheduledTask -TaskName "Converter YouTube-Spotify" -Confirm:$false
  ```
- Non spostare la cartella del programma senza ricreare l'attività.
