# SQL Datenbank VerleihDB – Script

Setze das in der [ERD-Gruppenarbeit](DB%20ERD%20VerleihDB%2C%20Optimieren%20und%20Gruppenarbeit.md) erarbeitete Modell mit SQL um und befülle die Datenbank mit den gemeinsam abgestimmten Beispieldaten.

## 1. Datenbank individuell erstellen

1. Erstelle eine eigene Datenbank nach dem gemeinsamen ER-Diagramm (`grp` beziehungsweise `grp2`). Arbeite in der Kommandozeile mit dem MySQL- oder MariaDB-Client.
2. Führe die Befehle direkt im Client aus oder schreibe ein SQL-Skript und führe dieses aus.
3. Lade das Skript in SharePoint hoch. Wenn du die Befehle direkt eingegeben hast, exportiere die Datenbank als SQL-Dump und lade diesen hoch.

Am Ende hat jedes Gruppenmitglied eine eigene Datenbank mit derselben Struktur.

## 2. Datenbank mit Beispieldaten befüllen

1. Erstelle mithilfe einer KI ein SQL-Skript mit Beispieldaten. Gib dazu die Tabellen, Datentypen und Einschränkungen aus eurem Modell an. Verwende erfundene Beispieldaten.
2. Entscheidet in der Gruppe, ob jede Person bestimmte Tabellen übernimmt oder einen eigenen Satz Beispieldaten für alle Tabellen erstellt.
3. Verwendet `AUTO_INCREMENT` für die dafür vorgesehenen Primärschlüssel. Achtet darauf, dass die Fremdschlüssel auf die richtigen Beispieldatensätze verweisen.
4. Führt eure Skripte zusammen oder tauscht sie untereinander aus. Prüft, ob am Ende alle dieselben Beispieldaten in ihren Datenbanken haben.

## 3. Anspruchsvolle SQL-Aufgaben formulieren

Erstellt gemeinsam Aufgaben zu Unterabfragen, zu deren Kombination mit Joins und zu den Abhängigkeiten zwischen Tabellen. Sammelt die Aufgaben in einem Dokument in dieser Reihenfolge:

1. `SELECT`-Abfragen
2. `INSERT`-Anweisungen
3. `DELETE`-Anweisungen
