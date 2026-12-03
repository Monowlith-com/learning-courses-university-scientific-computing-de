---
document_id: university_scientific_computing_de:studienweg
series_id: university_scientific_computing_de:_index
series_part: 39
document_version: 1.0.1
created: '2026-12-02'
updated: '2026-12-03'
title: Studienweg
author: Stephan Kühn
document_type: Begleitmaterial
project_name: Learning Courses
course: Wissenschaftliches Rechnen
language: de
group: Begleitmaterial
study_level: Universität · Bachelor-Niveau
study_role: Studienweg
categories:
- Bildung/Lernkurse
- Universität/Wissenschaftliches Rechnen
keywords:
- Wissenschaftliches Rechnen
- Studienweg
website: https://monowlith.com
github: https://github.com/Monowlith-com/learning-courses-university-scientific-computing-de
license: CC BY-NC-SA 4.0 International
---

# Studienweg {#studienweg}

## Vorbereitung und Arbeitsrhythmus {#S1}

Plane etwa 60–90 Stunden als unverbindliche Orientierung: 1–2 Stunden je Lektion, zusätzliche Zeit für Wiederholung und Abschlussprojekt. Für die Beispiele benötigst du Python 3, NumPy und SciPy. Nutze eine isolierte Umgebung, halte Versionen fest und führe Beispiele in separaten Skripten aus. Rechne kleine Fälle zuerst von Hand. Pro Lektion: Begriffe erklären, Beispiel reproduzieren, Aufgaben selbst lösen, Ergebnis gegen eine Referenz prüfen.

## Etappen und überprüfbare Meilensteine {#S2}

| Etappe | Bearbeitung | Nachweis |
|---|---|---|
| 1 | [M1](30-M01-L01.md)–[M2](30-M02-L01.md) | Auslöschung erklären, Array-Formen korrekt vorhersagen, Fehlerordnung messen |
| 2 | [M3](30-M03-L01.md)–[M4](30-M04-L01.md) | LU, QR, SVD und CG vergleichen; Residuum und Kondition trennen |
| 3 | [M5](30-M05-L01.md)–[M6](30-M06-L01.md) | Interpolation, Quadratur und Nullstellensuche prüfen; Regularisierung begründen |
| 4 | [M7](30-M07-L01.md)–[M8](30-M08-L01.md) | Stabilitätsgrenze berechnen und Randwertproblem diskretisieren |
| 5 | [M9](30-M09-L01.md)–[M10](30-M10-L01.md) | Statistischen Standardfehler, FFT-Bins und Speedup erklären; Simulationsbericht erstellen |

## Abschlussprojekt und Selbstbewertung {#S3}

Bearbeite [M10-L3](30-M10-L03.md): Leite das Wärmeleitungsmodell her, implementiere die Schrittformel, teste drei Gitter und ermittle die Fehlerordnung. Ein guter Bericht dokumentiert Gleichungen, Einheiten/Skalierung, Rand- und Anfangswerte, Konfiguration, Quellcode, Referenzlösung, Fehlertabelle, Stabilitätsdiagnose und Grenzen. Bewerte jede Kategorie mit 0 (fehlt), 1 (teilweise) oder 2 (nachvollziehbar und geprüft). Bei 12 Punkten aus den sechs Kategorien Modell, Implementierung, Reproduzierbarkeit, Fehlernachweis, Interpretation und Grenzen ist die Selbstbewertung vollständig; sie ist keine formale Prüfung. Vergleiche mit den Lösungen und wiederhole unklare Grundlagen.

## Weiterlernen {#S4}

Vertiefungen: anspruchsvollere elliptische und hyperbolische Probleme, Multigrid, fortgeschrittene Optimierung, Hochleistungsrechnen auf verteilten Systemen und Unsicherheitsquantifizierung. [Kursübersicht](20-Overview.md) · [Quellenverzeichnis](60-Sources.md).

Nach dem bisherigen Kernstoff und Abschlussprojekt folgen zwei freiwillige Vertiefungsmodule. Bearbeite die erste Lektion jedes Moduls als Einstieg; dokumentiere Modellannahmen und die Grenzen der synthetischen Beispiele.

- [M11 – Fortgeschrittene numerische Solver und Wellen](30-M11-L01.md)
- [M12 – Verteiltes und beschleunigtes Rechnen](30-M12-L01.md)
