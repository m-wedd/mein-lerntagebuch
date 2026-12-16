# Tag 5 – 16.12.2026: Mein erster Prototyp – das Plattenorakel

## Was habe ich gelernt?
- Guter Kontext vor dem Bauen spart viel Arbeit: Erst im Grill-me-Modus die Idee schärfen, dann Briefing und PRD schreiben, dann bauen lassen
- Claude Code baut am besten in kleinen Schritten, bei mir waren es fünf
- Git funktioniert am besten mit eigenem Branch, kleinen Commits und einer AGENTS.md mit festen Regeln
- Werkzeug-Ordner und rechnerspezifische Einstellungen gehören in die .gitignore, nicht ins Projekt

## Welches Problem hatte ich?
Bei der Endprüfung blieb die Enthüllung des Albums auf den Test-Screenshots leer.
Claude Code hat lange nach einem Fehler im Code gesucht.

## Wie habe ich es gelöst?
Der Code war in Ordnung: Der Testbrowser hält Animationen beim Fotografieren an.
Die Screenshots wurden deshalb ohne Animation gemacht. Ob die Animation gut aussieht,
prüfe ich selbst im Browser.