# SQL - Abfragen Sakila Filmverleih

Bearbeite die Aufgaben mit der Referenzdatenbank Sakila im MariaDB- oder MySQL-Client. Speichere deine Abfragen mit Aufgabennummern in einer `.sql`-Datei, wie bei der [Videospielverwaltung](SQL%20-%20Abfragen%20Videospielverwaltung.md).

## Vorbereitung

1. Falls `sakila` noch fehlt, erstelle eine leere Datenbank mit diesem Namen und importiere [sakila.sql](../Referenzdatenbanken/sakila.sql). Verwende bei Bedarf die [phpMyAdmin Anleitung](phpMyAdmin%20Anleitung.md).
2. Starte in XAMPP Apache und MySQL (MariaDB). Öffne den Client in der Kommandozeile. Bei einer XAMPP-Standardinstallation unter Windows lautet der Aufruf in PowerShell:

```powershell
& 'C:/xampp/mysql/bin/mysql.exe' -u root -p
```

3. Gib das Passwort deiner lokalen MariaDB ein. Wenn du lokal kein Passwort gesetzt hast, drücke Enter. Wähle danach mit `USE sakila;` die Übungsdatenbank.

## Aufgaben

1. Untersuche die Tabelle `staff` und finde den Fehler in den Daten. Die Korrektur in phpMyAdmin ist optional. Falls du den Fehler korrigierst, erledige zuerst alle übrigen Aufgaben, damit die Fremdschlüsselbeziehungen die weiteren Übungen nicht beeinträchtigen.
2. Ermittle, wie viele Städte pro Land erfasst sind.
3. Gib die Titel aller Filme mit Italienisch als Sprache aus.
4. Gib alle Filme aus, in denen Cameron Streep mitgespielt hat.
5. Sichere die Übungsdatenbank. Lösche danach die Länder ohne zugeordnete Stadt und anschliessend die Städte ohne zugeordnete Adresse.
6. Eröffne je einen Laden an **201 Effon-Alaiye Way** in Asuncion und an **692 Joliet Street** in Attika. Weise ihnen Sarah Baker beziehungsweise Melissa Garcia als Leitung zu.
7. Prüfe, ob jemand in deinem Laden für eine Filmausleihe mehr als CHF 15 bezahlt hat. Hast du die Wette gewonnen?
8. Ermittle die gesamten Einnahmen aus allen Zahlungen.
9. Gib die Kategorien aus, die weniger als 60 Filme enthalten. Zeige pro Kategorie auch die Anzahl Filme an.
10. Ermittle die Schauspielerinnen und Schauspieler aus «Details Packer».
11. Nenne drei Filme mit mehr mitwirkenden Schauspielerinnen und Schauspielern als «Details Packer».
12. Ermittle das Erscheinungsjahr des frühesten Films mit deutscher Synchronisation.
13. Ermittle, in welchem Laden am meisten Filme gelagert sind.
