# Automatic sync and notifications

## Turn it on (hourly)

Open PowerShell **in the program folder** and paste (right-click to paste):

```powershell
$dir = (Get-Location).Path
$a = New-ScheduledTaskAction -Execute (Get-Command pythonw).Source -Argument "`"$dir\converter.py`" auto" -WorkingDirectory $dir
$t = New-ScheduledTaskTrigger -Once -At (Get-Date).AddMinutes(1) -RepetitionInterval (New-TimeSpan -Hours 1)
$s = New-ScheduledTaskSettingsSet -StartWhenAvailable -AllowStartIfOnBatteries -MultipleInstances IgnoreNew
Register-ScheduledTask -TaskName "Converter YouTube-Spotify" -Action $a -Trigger $t -Settings $s
```

- Runs every hour **without opening any window** (it uses `pythonw`).
- If the PC was off at the scheduled time, it catches up as soon as you turn it on.
- Runs while you're signed in to Windows.

## The log

Each run is recorded in **`sync.log`**:
```
=== 2026-10-31 15:16 ===
  OK  ...
  ??  ...  (clip, non trovato)
Fatto: 1 elementi aggiunti alla playlist Spotify.
```
(*"Done: 1 item added to the Spotify playlist"*.) Past 1 MB it's renamed `sync.old.log` and a new one starts.

## Notifications

When a **new** video isn't found, a Windows notification appears (*"2 video non trovati su Spotify"* — 2 videos not found on Spotify — with the titles). Each video is notified **only once**, not on every run.

If you don't see notifications on screen:
- check the **Action Center** (Win + A): they arrive as *Windows PowerShell*;
- **Focus Assist** (or a full-screen app) hides them: *Settings → System → Focus assist*.

## Managing it

- Pause: *Task Scheduler → Library → "Converter YouTube-Spotify"* → right-click → **Disable**.
- Remove it:
  ```
  Unregister-ScheduledTask -TaskName "Converter YouTube-Spotify" -Confirm:$false
  ```
- Don't move the program folder without recreating the task.
