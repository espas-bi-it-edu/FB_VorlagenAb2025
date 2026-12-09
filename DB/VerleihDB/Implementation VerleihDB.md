# Implementation VerleihDB

In Phase 1 hast du ein konzeptionelles und ein logisches ER-Diagramm erstellt. Setze jetzt das logische Modell aus dem [Design der VerleihDB](Design%20VerleihDB.md) als funktionsfähige relationale Datenbank um.

## 1. Datenbank erstellen

Erstelle die Datenbank in MariaDB, vorzugsweise mit XAMPP. Wähle einen aussagekräftigen Namen, der zu den Projektvorgaben passt, zum Beispiel `VerleihDB`.

## 2. Tabellen umsetzen

Erstelle alle Tabellen gemäss dem logischen ER-Diagramm. Definiere für jede Tabelle die Primär- und Fremdschlüssel, geeignete Datentypen und notwendige Einschränkungen wie `NOT NULL`. Die Tabellenstruktur muss das Modell vollständig abbilden.

## 3. Beziehungen implementieren

Setze alle Beziehungen zwischen den Tabellen um. Prüfe, dass die Fremdschlüssel auf die vorgesehenen Primärschlüssel verweisen und die referenzielle Integrität gewahrt bleibt.

## 4. Datenbank prüfen

Prüfe den Tabellenaufbau, die Beziehungen und die Schlüsselfelder mit einem Datenbank-Tool oder mit SQL-Befehlen. Vergleiche das Ergebnis mit dem logischen ER-Diagramm.

## 5. Datenbank exportieren

Exportiere die vollständige Datenbank als `.sql`-Datei. Der Export dient als Sicherung und als Grundlage für die späteren SQL-Abfragen und die Web-Anbindung.

## Technische Vorgaben

Du kannst die Datenbank mit SQL-Befehlen oder mit Unterstützung eines Datenbank-Tools erstellen. Halte die Codier- und Strukturvorgaben aus dem Hauptauftrag ein.

## Umsetzung dokumentieren

Halte im Projektjournal fest, welche Entscheidungen du getroffen hast, wo du vom ursprünglichen ER-Diagramm abgewichen bist und wie du aufgetretene Probleme gelöst hast. Ergänze Screenshots, wenn sie deine Umsetzung nachvollziehbarer machen.

## Ergebnis der Phase

- Eine funktionsfähige relationale Datenbank
- Eine `.sql`-Exportdatei der Datenbank
- Eine strukturierte Dokumentation der Umsetzung im Projektjournal
