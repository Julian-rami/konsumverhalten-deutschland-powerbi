# Konsumverhalten in Deutschland: Preise, Branchen und EU-Vergleich

Power-BI-Dashboard zur Entwicklung von Inflation und realem Einzelhandelsumsatz in Deutschland seit 2019, mit Branchenvergleich und EU-Benchmark. Datengrundlage sind öffentliche Daten von Destatis und Eurostat.

> **English summary:** A four-page Power BI dashboard analyzing how inflation and prices have affected consumer behavior in Germany since 2019 (retail sales as proxy), including an industry breakdown and a benchmark against selected EU countries. Data: Destatis and Eurostat. Key result: in 2025, nominal retail sales are about 29 % above the 2019 average, but only about 6 % in real terms. Built with Power Query, a star-schema data model and DAX. This is a learning project; limitations are documented below.

## Fragestellung

Wie haben Inflation und Preise das Konsumverhalten in Deutschland seit 2019 verändert, und wo steht Deutschland im EU-Vergleich?

Als Näherung für das Konsumverhalten dient der Einzelhandelsumsatz (real und nominal). Das Verbrauchervertrauen bzw. Konsumklima ist **nicht** Teil des Dashboards.

## Dashboard

| Seite | Inhalt |
|---|---|
| **DE Allgemein** | Inflationsrate (VPI) sowie Umsatz nominal, Umsatz real und Preise im Vergleich (Ø 2019 = 100) |
| **Segmente** | Realer Umsatz nach Branche und Segment, wählbares Jahr |
| **Benchmark** | Realer Einzelhandelsumsatz Deutschland vs. ausgewählte EU-Länder und EU-27 |
| **Insights** | Vier Kernaussagen mit Handlungsempfehlungen und Kennzahlen 2025 |

![Überblick](screenshots/01_ueberblick.png)
![Segmente](screenshots/02_segmente.png)
![Benchmark](screenshots/03_benchmark.png)
![Insights](screenshots/04_insights.png)

Das Dashboard liegt als Power-BI-Datei und als PDF im Ordner [`dashboard/`](dashboard/).

## Ergebnisse (2025 gegenüber dem Durchschnitt 2019)

| Größe | Veränderung |
|---|---|
| Einzelhandelsumsatz nominal | +29,1 % |
| Einzelhandelsumsatz real | +6,2 % |
| Verbraucherpreise (VPI) | +22,6 % |

- **Preiseffekt:** Das nominale Umsatzplus erklärt sich zum großen Teil durch Preissteigerungen. Die Inflationsrate erreichte im Oktober 2022 mit 8,8 % ihren Höchstwert.
- **Branchen (real):** Online-Handel (+54,4 %), Apotheken (+24,1 %) und Drogerie (+16,8 %) liegen über dem Niveau von 2019. Textilien (−22,5 %), Möbel und Hausrat (−16,7 %), Kaufhäuser (−15,8 %) und Bekleidung (−14,1 %) liegen darunter.
- **EU-Vergleich (real):** Deutschland +6,2 %, EU-27 +8,6 % (Differenz −2,3 Prozentpunkte). Polen +23,7 %, Frankreich +13,5 %, Spanien +8,4 %, Niederlande +6,9 %, Österreich −0,4 %, Italien −2,6 %.

Die Empfehlungen im Dashboard sind Hypothesen. Die Daten zeigen, was passiert ist, nicht warum.

## Datenquellen

| Quelle | Inhalt | Details |
|---|---|---|
| Destatis, GENESIS-Online | Umsatzindex im Einzelhandel | Tabelle **45212-0005**, Deutschland, Monate, real und nominal, kalender- und saisonbereinigt, WZ 2008, Basis 2021 = 100 |
| Destatis, GENESIS-Online | Verbraucherpreisindex | Tabelle **61111-0002**, Index und Veränderung gegenüber Vorjahres- und Vormonat, Basis 2020 = 100 |
| Eurostat | Einzelhandelsvolumen | Tabelle **sts_trtu_m**, *Volume of sales*, NACE G47, saison- und kalenderbereinigt, Basis 2021 = 100, Stand 17.11.2026 |

Zeitraum: Januar 2019 bis September 2026.

**Länderauswahl im Benchmark:** Deutschland, Frankreich, Niederlande, Polen, Italien, Österreich, Spanien und EU-27. Die Auswahl orientiert sich an wichtigen EU-Handelspartnern Deutschlands, Spanien ist als große Konsum-Volkswirtschaft ergänzt.

### Daten selbst beziehen

Die Rohdaten sind nicht im Repository enthalten, bitte die Nutzungsbedingungen der Anbieter beachten. Zum Nachbauen:

1. **Destatis:** Tabellen 45212-0005 und 61111-0002 in GENESIS-Online als CSV abrufen (Zeitraum ab 2019, alle Monate).
2. **Eurostat:** Tabelle `sts_trtu_m` im Data Browser öffnen und als SDMX-CSV herunterladen. In Power Query auf *Volume of sales*, *Seasonally and calendar adjusted data*, *Index, 2021=100*, NACE G47 und die oben genannten Länder filtern.

## Vorgehen

**Datenaufbereitung (Power Query)**
- Kopf- und Fußzeilen der Destatis-Dateien entfernen, Platzhalter für noch nicht veröffentlichte Werte (`...`) in `null` umwandeln.
- Zahlenformate: Destatis nutzt das Dezimalkomma, Eurostat den Dezimalpunkt. Beim Import jeweils das passende Gebietsschema wählen, sonst werden Werte wie `101.9` als `1019` gelesen.
- Datumsspalte aus Jahr und Monat bzw. aus der Eurostat-Zeitangabe erzeugen.
- Eurostat-Datei auf Indikator, Bereinigung, Einheit, Branche und Länder filtern und Ländernamen eindeutschen.

**Datenmodell**
- Sternschema mit den Faktentabellen `Einzelhandel`, `VPI` und `Eurostat`.
- `Dim_Kalender`: lückenloser Tageskalender (als Datumstabelle markiert), mit Monatsanfang als Zeitachse für die Monatsdaten.
- `Dim_Branche`: Kurznamen, Segmente und eine Ebenen-Spalte, die verhindert, dass sich überlappende WZ-Ebenen doppelt gezählt werden.

**Kennzahlen (DAX)**
- Alle Indizes werden auf den Durchschnitt 2019 = 100 umgerechnet, weil die Quellen unterschiedliche Basisjahre haben (2020 und 2021).
- Wachstum gegenüber 2019 sowie dynamische Diagrammtitel, die das im Slicer gewählte Jahr anzeigen.

```dax
Umsatz real =
VAR _akt = AVERAGE ( Einzelhandel[Real_KalSaisonBer] )
VAR _basis =
    CALCULATE (
        AVERAGE ( Einzelhandel[Real_KalSaisonBer] ),
        REMOVEFILTERS ( Dim_Kalender ),
        Dim_Kalender[Jahr] = 2019
    )
RETURN
    DIVIDE ( _akt, _basis ) * 100
```

## Grenzen und Hinweise zur Interpretation

- **Methodenbruch:** Destatis hat die Methodik der Konjunkturstatistik im Einzelhandel ab dem Berichtsmonat Mai 2026 umgestellt und im September 2026 eine neue Stichprobe eingeführt. Werte ab Mai 2026 sind nur eingeschränkt mit früheren Monaten vergleichbar. Die Kernaussagen basieren deshalb auf dem vollständigen Jahr 2025.
- **Segmente:** Segmentwerte sind ungewichtete Durchschnitte der Branchenindizes, große Branchen zählen also genauso viel wie kleine. Das Segment "Gesundheit & Körperpflege" ist eine eigene Einteilung.
- **Online-Handel:** Die Zuordnung erfolgt nach dem Tätigkeitsschwerpunkt der Unternehmen. Ein Teil des Anstiegs kann Verlagerung aus dem stationären Handel sein.
- **Verbraucherpreisindex:** Der VPI umfasst alle Güter und Dienstleistungen, nicht nur den Einzelhandel, und ist nicht saisonbereinigt.
- **Destatis vs. Eurostat:** Methodik und Bereinigung können abweichen. Die deutschen Werte stimmen für 2025 in beiden Quellen überein (+6,2 %).
- **Vorläufige Werte:** Einzelne Eurostat-Werte sind vorläufig bzw. geschätzt (u. a. Frankreich 09/2026).
- **Kausalität:** Das Dashboard beschreibt Entwicklungen und belegt keine Ursachen.

## Was ich dabei gelernt habe

- Indizes mit unterschiedlichen Basisjahren lassen sich nicht direkt vergleichen und müssen vorher auf einen gemeinsamen Zeitraum umgerechnet werden.
- Überlappende Gliederungsebenen führen zu Doppelzählung, wenn man sie nicht ausdrücklich trennt.
- Methodenbrüche und Datengrenzen gehören sichtbar ins Dashboard.
- Zahlen im Dashboard sollten immer gegen die Quelldatei geprüft werden.

## Tools

Power BI Desktop, Power Query, DAX, Datenmodellierung (Sternschema)

## Autor

Julian Subagiyo, [LinkedIn](https://www.linkedin.com/in/julian-subagiyo-803193231/)
