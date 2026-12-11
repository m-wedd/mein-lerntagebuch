# Tag 1 – 11.12.2026: Git-Grundlagen

## Was habe ich gelernt?
- Git speichert Änderungen als Snapshots (Commits)
- Der Grund-Ablauf: add → commit → push → pull
- Mit Branches kann ich ausprobieren, ohne `main` kaputt zu machen
- Ein Pull Request auf GitHub führt einen Branch zurück in `main`
- Heute dazu: ein Repo mit `git init` selbst anlegen und mit GitHub verbinden

## Welches Problem hatte ich?
Beim ersten `git push` hat GitHub mein Passwort abgelehnt.

## Wie habe ich es gelöst?
GitHub akzeptiert für Git kein normales Passwort mehr. Ich habe einen
Personal Access Token erstellt und ihn beim Push statt des Passworts eingegeben.
Der Mac hat ihn im Schlüsselbund gespeichert, seitdem klappt es automatisch.