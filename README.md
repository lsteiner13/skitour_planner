# Projekt 28 – Skitour planen

MATLAB-Gruppenprojekt: Aus einem Geländemodell (tiris, Land Tirol) wird eine Hangneigungskarte berechnet, die schnellste und eine sicherere Aufstiegsroute auf einen Gipfel bei Innsbruck bestimmt und geprüft, wie stabil diese Route gegenüber Höhenfehlern im Gelände ist. Grundlage für die Gehzeit ist eine selbst aufgezeichnete Tour.

> **Hinweis:** Dies ist ein Lehrmodell und keine Grundlage für echte Tourenentscheidungen.

## Gruppe

| Name | Federführung |
|------|--------------|
| Fabian Wirnsberger | AP 1 – Gelände per Faltung |
| _Name 2_ | AP 2 – Gehzeitmodell |
| _Name 3_ | AP 3 – Optimale Route |
| _Name 4_ | AP 4 – Unsicherheit |

Lehrveranstaltung: _Name der LV_ · Abgabe: 26.01.2027

## Arbeitspakete

| AP | Inhalt | Methoden |
|----|--------|----------|
| 1 | Hangneigung, Exposition, Steilhangkarte (30°/35°/40°), Schattenrelief | Gaußglättung und Sobel-Kerne per `conv2` |
| 2 | Gehzeitmodell nach Tobler, `v = v₀·exp(−b·|s + c|)` | GPX-Glättung, Parameterfit mit `lsqcurvefit` |
| 3 | Schnellste und sicherere Route (Strafterm λ für Zellen > 30°) | Eigener Dijkstra, Gegencheck mit `graph`/`shortestpath` |
| 4 | Stabilität der Route bei Höhenfehlern | Korreliertes Rauschen, ≥ 100 Monte-Carlo-Läufe |

## Schnittstellen

| Von | An | Inhalt |
|-----|----|--------|
| AP 1 | AP 3, AP 4 | Höhenmatrix `Z`, Rasterweite `d`, Neigungsmatrix in Grad, Koordinaten |
| AP 2 | AP 3 | `gehzeit(Distanz, Höhendifferenz)` mit gefitteten Parametern |
| AP 3 | AP 4 | `route = besteRoute(Z, d, Start, Ziel, lambda)` |

Einheiten: Meter, Sekunden, Grad. Die endgültigen Funktionsnamen, Ein- und Ausgaben und Dateiformate stehen in `docs/schnittstellen.md`.

## Projektstruktur

```
.
├── main.m              % erzeugt alle Ergebnisse und Abbildungen
├── ap1_gelaende/       % Neigung, Exposition, Schattenrelief
├── ap2_gehzeit/        % GPX-Verarbeitung, Tobler-Fit
├── ap3_route/          % Dijkstra, Kostenfunktionen, Kompromisskurve
├── ap4_unsicherheit/   % Rauschmodell, Monte-Carlo
├── tests/              % Tests (schiefe Ebene, Kegel, Testgitter)
├── data/
│   ├── raw/            % Rohdaten (nicht im Repo, siehe unten)
│   └── processed/      % Ausschnitt als Matrix Z mit d, Ursprung, EPSG
├── docs/               % Schnittstellen, Bericht, Folien
└── results/            % erzeugte Abbildungen
```

## Voraussetzungen

- MATLAB (Version: _eintragen_)
- Optimization Toolbox (`lsqcurvefit`)
- Mapping Toolbox (`readgeoraster`), nur falls das Geländemodell nicht vorab exportiert wird

## Daten

**Geländemodell:** Digitales Geländemodell des Landes Tirol (tiris, Laserscan), Ausschnitt von ca. 3 × 3 km (Gebiet: _Axamer Lizum / Sellrain / Patscherkofel_). Kostenloser Download: *Freie Laserscandaten und Orthofotos, Land Tirol*. Die Rohdaten (50 cm bzw. 1 m) werden auf 5 bzw. 10 m gemittelt und als Matrix mit Rasterweite, Ursprungskoordinaten und EPSG-Code gespeichert.

**GPS-Aufzeichnung:** GPX-Datei einer Tour oder Wanderung mit mindestens 500 Höhenmetern.

Große Rohdaten und persönliche GPS-Spuren liegen **nicht** im Repository (siehe `.gitignore`). So kommen die Daten an die richtige Stelle:

1. Laserscan-Blätter herunterladen und nach `data/raw/` legen.
2. Das Vorverarbeitungsskript _eintragen_ ausführen, es schreibt `data/processed/gelaende.mat`.
3. Eigene GPX-Datei als `data/raw/tour.gpx` ablegen.

## Ausführen

```matlab
>> main
```

`main.m` liest die Daten ein, führt alle Arbeitspakete aus und schreibt die Abbildungen nach `results/`.

## Tests

| Test | Kriterium |
|------|-----------|
| Neigungsfunktion an schiefer Ebene (30°) und Kegel | Fehler im Inneren < 0,1° |
| Gehzeitmodell an der eigenen Tour | Abweichung von der gemessenen Gehzeit höchstens wenige Prozent |
| Eigener Dijkstra gegen `shortestpath` | Gleiche Gesamtkosten (bis auf Rundung) |
| Kleines Testgitter | Kosten von Hand nachgerechnet |

## Ergebnisse

_Hier später Abbildungen einbinden, z. B. Steilhangkarte, Tobler-Fit, Route auf der Karte, Häufigkeitskarte der Route, Histogramm der Gehzeit._

## Quellen

- Land Tirol: Freie Laserscandaten und Orthofotos (tiris)
- Tobler, W.: Hiking Function (1993)
