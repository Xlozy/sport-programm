# Sport

Übungen definieren (Name, selbst gezeichnetes Doodle), zu Trainings zusammenstellen (Dauer pro
Einheit, Pausen als eigene Einheit) und als Timer mit Tonsignalen laufen lassen.

## Technik

- Eine einzelne HTML-Datei (`index.html`), kein Build-Schritt, kein Framework. Schriften (IBM Plex
  Sans/Mono, Comic Neue, OFL) sind eingebettet, die App läuft offline.
- Daten lokal in `localStorage`; Sync über die GitHub-Contents-API mit dem Daten-Repo
  `sport-data` (Einstellungen → GitHub-Sync, Fine-grained PAT mit «Contents: Read and write»).
- Datenformat: `{ app, version, uebungen: {id: {...}}, trainings: {id: {...}}, notizen: {id: {...}} }`,
  jeder Record mit `id` und `modified`, Löschen als `deleted: true`. Merge pro Record nach `modified`.

## Verwenden

`index.html` öffnen (per Doppelklick, über GitHub Pages oder als Home-Bildschirm-App).
Zwei Designs (Neutral, Comic) in den Einstellungen.

## Töne

5 s Vorlauf mit drei kurzen Tönen, dann Start. Pro Übung: Start · Halbzeit · ¾ (zwei kurze) · Ende.
Pausen ohne Ton. Auf dem iPhone werden die Töne mit dem Start-Button freigeschaltet; die App hält
den Bildschirm wach (Wake Lock), solange der Timer läuft.

## Icons

`icon.svg` ist die Quelle (Stoppuhr im Umriss, weiss auf schwarz). PNGs und `favicon.ico` daraus mit Pillow gerendert.
