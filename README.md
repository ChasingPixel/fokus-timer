# Fokus-Timer

Ein einfacher Pomodoro-Timer im Browser – kein Build-Prozess, keine Abhängigkeiten.

## Funktionen

- Drei Modi: Fokus (25 Min), Kurze Pause (5 Min), Lange Pause (15 Min)
- Fortschrittsring mit Countdown-Anzeige
- Automatischer Wechsel zwischen Fokus- und Pausen-Runden (jede 4. Runde eine lange Pause)
- Akustisches Signal beim Ende einer Runde
- Live-Anzeige der verbleibenden Zeit im Browser-Tab-Titel

## Verwendung

Öffne `index.html` direkt im Browser, oder starte den mitgelieferten lokalen Server:

```powershell
./serve.ps1
```

Der Server läuft anschließend standardmäßig auf [http://localhost:8123](http://localhost:8123). Der Port lässt sich über den Parameter `-Port` anpassen:

```powershell
./serve.ps1 -Port 9000
```
