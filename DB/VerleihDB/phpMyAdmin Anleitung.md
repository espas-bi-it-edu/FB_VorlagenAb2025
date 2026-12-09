# phpMyAdmin Anleitung

Mit phpMyAdmin kannst du lokale MariaDB-Datenbanken anlegen, SQL-Dateien importieren und deine Arbeit exportieren.

## 1. phpMyAdmin öffnen

1. Öffne das XAMPP Control Panel und starte **Apache** und **MySQL**. Das Modul **MySQL** startet die mitgelieferte MariaDB.
2. Klicke beim MySQL-Modul auf **Admin** oder öffne im Browser `http://localhost/phpmyadmin/`.

## 2. Datenbank importieren

1. Lege unter **Datenbanken** eine leere Datenbank an. Verwende den Namen der Referenzdatenbank, zum Beispiel `fw_sqlTraining` oder `sakila`.
2. Wähle die neue Datenbank links aus und öffne den Reiter **Importieren**.
3. Wähle die passende `.sql`-Datei aus den [Referenzdatenbanken](../Referenzdatenbanken), zum Beispiel `fw_sqlTraining.sql`. Prüfe Datenbank, Datei und Zeichencodierung (normalerweise UTF-8).
4. Starte den Import. Prüfe die Erfolgsmeldung und kontrolliere, ob die erwarteten Tabellen und Datensätze vorhanden sind.

## 3. Datenbank exportieren

1. Wähle links die Datenbank und öffne den Reiter **Exportieren**.
2. Wähle das Format **SQL**. Für einen vollständigen Export kannst du die Methode **Schnell** verwenden. Prüfe bei einem angepassten Export, welche Tabellen, Strukturen und Daten enthalten sind.
3. Klicke auf **Exportieren** und speichere die `.sql`-Datei.

## Zusatzaufgabe mit SQL-Befehlen

1. Lege mit `CREATE DATABASE` eine neue Datenbank nach dem Muster `fachwoche_kürzel` an, zum Beispiel `fachwoche_fim`.
2. Erstelle die Tabellen aus deinem Modell mit `CREATE TABLE`. Definiere die Attribute und setze `PRIMARY KEY` und `FOREIGN KEY`.
3. Schreibe ein Skript, das mit `INSERT INTO` pro Tabelle zwei bis drei Beispieldatensätze einfügt. Beachte die Abhängigkeiten zwischen den Tabellen.
