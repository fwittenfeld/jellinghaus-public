# Wallenbrücker Wörterbuch

Historischer Wortschatz, neu erschlossen: eine durchsuchbare und hörbare
Aufbereitung der alphabetischen Wörtersammlung aus Hermann Friedrich
Jellinghaus' *Westfälischer Grammatik. Die Laute und Flexionen der
Ravensbergischen Mundart, mit einem Wörterbuche* (Norden, 1885). Die Vorlage
ist kein eigenständiges Wörterbuch, sondern Teil einer Grammatik (Seiten 116–156).

Die Einträge wurden von Gerhard Heining aufgearbeitet und eingesprochen. Das
Projekt wurde fachlich von Dr. Robert Damme unterstützt; die technische
Betreuung übernimmt Felix Wittenfeld.

Die Daten in diesem Repository werden automatisch aus dem redaktionellen
Quellprojekt erzeugt. Bitte bearbeite `web/data/dictionary.json` nicht von Hand.

## Lokal ansehen

Da die Seite ihre Daten mit `fetch()` lädt, sollte sie über einen lokalen
Webserver geöffnet werden:

```bash
python -m http.server 8000 --directory web
```

Danach ist sie unter <http://localhost:8000> erreichbar.

## Quelle

Das digitalisierte Original ist beim Internet Archive verfügbar:

<https://archive.org/details/westflischegra00jelluoft/page/116/mode/2up>

## Daten, Aufnahmen und Lizenzen

Die Stammdaten als CSV liegen unter `web/downloads/`, die FLAC-Aufnahmen unter
`web/audio/<Buchseite>/<Eintrags-ID>.flac`. Die Eintrags-ID verbindet Daten und Audio.
Über **Code → Download ZIP** lässt sich der gesamte Stand herunterladen.
Für wissenschaftliche Arbeiten bitte den verwendeten Commit angeben.

Unter `web/downloads/` liegt auch die automatisch gesetzte A4-Druckausgabe
als PDF. Sie verwendet denselben freigegebenen Textstand wie die Website,
ohne automatisch erzeugte Themen oder Suchbegriffe. Für beidseitigen Druck
100 % Größe und Wenden an der langen Kante wählen.

Eine noch nicht zugeordnete Aufnahme bleibt unter `web/audio/unassigned/`
erhalten und zählt nicht als vertonter Eintrag. Der [Import-Prüfbericht](RECORDINGS_IMPORT.json)
dokumentiert die Lieferung vom 25.10.2026, übersprungene bytegleiche Dubletten
und beim vollständigen Decodieren auffällige Dateien. Defekte Aufnahmen werden
im Quellprojekt separat archiviert, nicht als Audiodateien veröffentlicht und
weder zur Wiedergabe angeboten noch in der Audio-Statistik mitgezählt;
die technische Prüfung bestätigt nicht die inhaltlich richtige Aussprache.

Redaktionelle Daten und Aufnahmen von **Gerhard Heining**: **CC BY 4.0**.
Eigener Code: **MIT**. Schrift Charis: **SIL OFL 1.1**.
Die historische Quelle ist gemeinfrei. Automatische Suchanreicherungen gehören
nicht zum CSV-Stammdatensatz und sind nicht fachlich geprüft.

Siehe [Lizenzübersicht](LICENSE), [Code-Lizenz](LICENSE-CODE.txt)
und [Quellen und Rechte](NOTICE.md).
