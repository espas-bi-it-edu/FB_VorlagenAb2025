# Design VerleihDB

Entwirf das Datenbankmodell für die Verwaltung und Ausleihe von Computerbauteilen. Verwende dazu die Stories und die Vorgaben aus Phase 1 des Hauptauftrags.

## Datenbankmodell erstellen

1. Leite aus den Stories die Entitäten und ihre Beziehungen ab. Stelle sie in einem konzeptionellen ER-Diagramm dar.
2. Überführe das konzeptionelle Modell in ein logisches, relationales ER-Diagramm. Ergänze die Attribute und kennzeichne Primär- und Fremdschlüssel.

## Tabellennamen

Verwende im logischen Modell die vorgegebenen Namen. So lassen sich die Entwürfe leichter vergleichen.

| Tabelle | Vorgabe |
| --- | --- |
| `Inventar` | Pflicht |
| `Ausleihe` | Pflicht |
| `Personen` | Pflicht |
| `Produkttyp` | Pflicht |
| `Reservation` | Optional |

Dein logisches ER-Diagramm ist die Grundlage für die [Implementation der VerleihDB](Implementation%20VerleihDB.md).
