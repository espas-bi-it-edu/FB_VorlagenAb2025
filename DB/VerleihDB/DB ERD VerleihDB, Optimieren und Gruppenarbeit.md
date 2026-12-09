# DB ERD VerleihDB, Optimieren und Gruppenarbeit

Überarbeite dein VerleihDB-Modell aus der ersten Fachwoche. Vergleicht anschliessend eure Entwürfe und erstellt ein gemeinsames ER-Diagramm für die nächste Umsetzung.

## 1. Eigenes ER-Diagramm überarbeiten

1. Prüfe dein bisheriges ER-Diagramm auf Modellierungsfehler, Redundanzen und unklare Beziehungen. Berücksichtige dabei, was dir bei der ersten [Implementation](Implementation%20VerleihDB.md) aufgefallen ist.
2. Überarbeite das Modell so, dass Tabellen und Beziehungen konsistent sind und die Anforderungen aus den Stories abdecken.
3. Dokumentiere deine Erkenntnisse und visualisiere die Änderungen im überarbeiteten ER-Diagramm. Kennzeichne die überarbeitete Version mit `v2` am Ende des Namens.

## 2. Entwürfe in der Gruppe vergleichen

Bildet Gruppen ab zwei Personen. Stellt euch eure Diagramme im IT-Lab oder in einem Raum mit Bildschirm vor. Besprecht strukturelle Unterschiede, alternative Ansätze und konkrete Stärken oder Schwachstellen der Modelle.

## 3. Gemeinsames ER-Diagramm erstellen

Führt die besten Lösungen aus euren Entwürfen zu einem gemeinsamen Modell zusammen. Legt dabei fest:

- Tabellenstruktur und Beziehungen
- Datentypen der Attribute
- Primär- und Fremdschlüssel sowie sinnvolle Constraints wie `NOT NULL`, `UNIQUE` und `CHECK`
- Den Einsatz von `AUTO_INCREMENT` für eindeutige IDs

Benennt das gemeinsame Modell mit der Endung `grp`. Eine zweite Gruppe verwendet `grp2`. Haltet eure Modellierungsentscheidungen mit Begründung fest.

Am Ende habt ihr ein gemeinsames Diagramm, das alle identisch umsetzen und mit denselben Beispieldaten befüllen können. Verwendet es für das [SQL-Skript der VerleihDB](SQL%20Datenbank%20VerleihDB_%20Script.md).
