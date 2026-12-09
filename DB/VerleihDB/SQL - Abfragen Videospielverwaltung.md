# SQL - Abfragen Videospielverwaltung

Übe SQL-Abfragen mit der Videospielverwaltung. Alle arbeiten mit denselben Referenzdaten, damit ihr eure Resultate vergleichen könnt.

## Vorbereitung

1. Erstelle die leere Datenbank `sakila` und importiere [sakila.sql](../Referenzdatenbanken/sakila.sql) mit Struktur und Daten. Exportiere sie wieder und vergleiche die Exportdatei mit der Referenzdatei, zum Beispiel in VS Code. Halte deine Feststellung fest.
2. Erstelle die leere Datenbank `fw_sqlTraining` und importiere [fw_sqlTraining.sql](../Referenzdatenbanken/fw_sqlTraining.sql). Die [phpMyAdmin Anleitung](phpMyAdmin%20Anleitung.md) führt dich durch Import und Export.
3. Wähle `fw_sqlTraining` und führe die Abfragen im Reiter **SQL** aus. Optional kannst du **Abfragefeld weiterhin anzeigen** (englisch **Retain query box**) aktivieren.

Die Referenzdatenbank enthält Spiele, Genres, Plattformen, Publisher, Lagerbestände und Standorte. Im Aufgabentext stehen die Tabellennamen ohne Präfix. Verwende im SQL die Namen und Schreibweisen aus dem Dump. Beispielsweise heisst der Fremdschlüssel in `FW_Spiel` `Genre_ID` und der zugehörige Primärschlüssel in `FW_Genre` `GenreID`.

Speichere deine Abfragen blockweise in `.sql`-Dateien. Verwende für den Einstieg das Muster `xyz_FW<x.x>_Einstiegsaufgaben.sql`. Benenne die weiteren Dateien nach dem Aufgabenblock und vermerke die Aufgabennummer jeweils in einem SQL-Kommentar. Lege die Dateien gemäss den Vorgehensweisen im Hauptauftrag in SharePoint ab.

## Einstiegsaufgaben

1. Gib alle Spiele mit allen Attributen aus. (`SELECT`)
2. Gib Titel und Altersfreigabe aller Spiele aus. Verwende für die Altersfreigabe den Alias `FSK`. (`SELECT`, `AS`)
3. Gib Titel und Altersfreigabe aller Spiele mit einer Altersfreigabe von höchstens 12 aus. (`WHERE`, `<=`)
4. Gib die Titel aller Spiele aus, die mit R beginnen. (`LIKE`)
5. Gib die Titel aller Spiele aus, die ein E oder e enthalten. (`LIKE`)
6. Gib Titel und Altersfreigabe aller Spiele aus, die ab 12 oder ab 16 freigegeben sind. (`IN`)
7. Gib Titel und Preis aller Spiele zwischen CHF 10 und CHF 30 aus. (`BETWEEN`)
8. Gib Titel und Preis aller Spiele aus. Sortiere aufsteigend nach dem Preis. (`ORDER BY`)
9. Gib den tiefsten Spielpreis aus. (`MIN`)
10. Gib die Summe aller Spielpreise aus. (`SUM`)

## Fortgeschrittene Aufgaben

1. Gib Titel und Preis aller Spiele zwischen CHF 10 und CHF 40 aus. Sortiere absteigend nach Titel.
2. Gib Titel, Altersfreigabe und Preis aller Spiele aus, die mindestens CHF 30 kosten und ab 16 freigegeben sind.
3. Gib Titel, Altersfreigabe und Preis aller Spiele aus, die höchstens CHF 20 kosten oder eine Altersfreigabe von höchstens 12 haben.
4. Gruppiere nach Altersfreigabe und gib je Gruppe die Summe der Spielpreise aus.
5. Begrenze das Resultat aus Aufgabe 4 auf drei Zeilen.
6. Gib die Titel aller Spiele aus dem Genre «Action» aus. Prüfe die Schlüsselspalten in beiden Tabellen.
7. Gib Titel und Preis aller Spiele für die PS aus.
8. Gib die Titel aller Spiele aus, von denen mindestens zwei Stück auf Lager sind.
9. Gib die Titel aller Spiele aus, von denen am Standort Zürich mindestens ein Stück auf Lager ist.
10. Gib Titel und Preis aller Action-Spiele für Xbox aus.
11. Gruppiere nach Genre und gib nur Genres aus, bei denen die Summe der Spielpreise über CHF 40 liegt. Zeige Genre und Summe an.

## Weitere Aufgaben

1. Ermittle für Capcom und Ubisoft die Anzahl veröffentlichter Spiele je Genre. Sortiere die Resultate absteigend nach Genre. Zur Kontrolle enthält die Referenzdatenbank insgesamt ein Spiel von Capcom und zwei von Ubisoft.
2. Gib den Titel des günstigsten Spiels aus.
3. Ermittle, wie viele Spiele sich an jedem Standort befinden.
4. Gib Titel, Altersfreigabe, Preis, Standort, Lagerbestand, Plattform und Publisher aller Spiele aus. Sortiere aufsteigend nach Spieltitel und verwende bei Bedarf aussagekräftige Aliase.
