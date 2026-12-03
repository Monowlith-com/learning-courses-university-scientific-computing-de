---
document_id: university_scientific_computing_de:introduction
series_id: university_scientific_computing_de:_index
series_part: 1
document_version: 1.0.1
created: '2026-12-02'
updated: '2026-12-03'
title: Einführung – Wissenschaftliches Rechnen
author: Stephan Kühn
document_type: Einführung
project_name: Learning Courses
course: Wissenschaftliches Rechnen
language: de
group: Kursbegleitung
study_level: Universität · Bachelor-Niveau
study_role: Facheinstieg
categories:
- Bildung/Lernkurse
- Universität/Wissenschaftliches Rechnen
keywords:
- Wissenschaftliches Rechnen
- Einführung
website: https://monowlith.com
github: https://github.com/Monowlith-com/learning-courses-university-scientific-computing-de
license: CC BY-NC-SA 4.0 International
---

# Einführung – Wissenschaftliches Rechnen {#introduction}

## Was ist wissenschaftliches Rechnen? {#S1}

Wissenschaftliches Rechnen verbindet mathematische Modellbildung, numerische Algorithmen und Programmierung, um wissenschaftliche Fragestellungen quantitativ zu untersuchen. Nicht jedes mathematische Modell lässt sich durch eine geschlossene Formel lösen; numerische Verfahren erzeugen kontrollierbare Näherungen. Im Mittelpunkt steht nicht die bloße Programmierung, sondern die begründete Aussagekraft der Ergebnisse.

## Warum Näherungen wichtig sind {#S2}

Experimente, theoretische Modelle und Simulationen ergänzen sich. Eine Simulation kann etwa den Wärmefluss in einem Material, eine Parameterabhängigkeit oder den Einfluss unsicherer Eingangsdaten untersuchen. Sie ermöglicht systematische Variantenstudien, ohne dass jede Variante realisiert werden muss. Das Resultat bleibt von Annahmen, Datenqualität und Rechengenauigkeit abhängig.

## Zentrale Fragen {#S3}

Wie übersetzt man eine reale Frage in Gleichungen und Randbedingungen? Wie empfindlich ist die Lösung gegenüber Störungen? Welche Diskretisierung ist konsistent und stabil? Wie lässt sich eine Fehlergrenze oder eine verlässliche empirische Fehlerabschätzung gewinnen? Wie skaliert der Rechenaufwand bei feineren Gittern?

## Grundlagen und Teilgebiete {#S4}

Analysis beschreibt Änderungen und Grenzwerte; lineare Algebra stellt Beziehungen zwischen vielen Unbekannten dar; Wahrscheinlichkeit und Statistik modellieren Unsicherheit. Numerische Mathematik entwickelt und analysiert Näherungsverfahren, etwa für Gleichungssysteme, Integrale und Differentialgleichungen. Rechnerarchitektur, Datenstrukturen und Parallelisierung bestimmen, welche dieser Verfahren bei großen Problemen praktisch nutzbar sind.

## Methoden und wissenschaftliche Denkweise {#S5}

Formuliere zuerst Größen, Einheiten, Modellannahmen und Anfangs- oder Randwerte. Wähle eine Diskretisierung und einen Solver, dokumentiere Parameter und Daten. Verifikation prüft die Lösung des formulierten Modells, zum Beispiel mit einer bekannten Referenzlösung und Gitterverfeinerung. Validierung vergleicht das Modell mit unabhängigen Beobachtungen. Fehler durch Modell, Daten, Diskretisierung und Gleitkomma dürfen dabei nicht verwechselt werden.

## Anwendungsgebiete {#S6}

Bei Wärmeleitung liefert eine räumliche Diskretisierung ein System gekoppelter Gleichungen. In der Strömungsmechanik sichern konservative Zellflüsse die Massenbilanz. Bei der Auswertung von Sensorreihen helfen Fourier-Transformationen, Frequenzanteile zu bestimmen. In der Parameterrekonstruktion begrenzt Regularisierung die Verstärkung von Messrauschen. Solche Anwendungen erfordern fachliche Prüfung der jeweiligen Modellannahmen.

## Beziehungen zu Nachbardisziplinen {#S7}

Mathematik begründet Konvergenz und Stabilität; Informatik entwickelt effiziente Datenstrukturen, Software und Laufzeitmodelle. Physik, Chemie, Biologie und Ingenieurwissenschaften liefern die zugrunde liegenden Modelle sowie Experimente. Datenwissenschaft ergänzt modellbasierte Berechnungen durch statistische Schlussfolgerungen. Keine der Disziplinen allein garantiert eine zutreffende Vorhersage.

## Ausblick {#S8}

Zuverlässiges Rechnen ist ein iterativer Prozess: Frage präzisieren, Modell formulieren, Algorithmus wählen, implementieren, Fehler untersuchen und Ergebnisse erklären. Die folgenden Lektionen führen schrittweise von Gleitkomma und linearen Systemen zu Simulation, Unsicherheit und Parallelisierung. Die [Kursübersicht](20-Overview.md) zeigt den vollständigen Lernweg.

## Quellen {#S9}

- [Universität Heidelberg – List of Modules](https://mastersc.iwr.uni-heidelberg.de/program-overview/list-of-modules) · Modulübersicht (2024 SoSe), MM12/15/16/25, IDPA, IHASC, ISV · Zuletzt abgerufen: 2026-12-02
- [TUM – Contents of the Degree Program](https://www.cit.tum.de/en/cit/studium/studiengaenge/master-computational-science-engineering/contents/) · Module Overview und Exemplary Study Plan (ab WS 2021/22) · Zuletzt abgerufen: 2026-12-02
- [Driscoll & Braun – Fundamentals of Numerical Computation](https://fncbook.com/) · Inhaltsübersicht, Numerik und Differentialgleichungen · Zuletzt abgerufen: 2026-12-02
- [TUM – High performance computing for engineers](https://www.epc.ed.tum.de/en/lnm/teaching/high-performance-computing-for-engineers/) · Content: Performance-Modellierung und Parallelskalierung · Zuletzt abgerufen: 2026-12-02

Die zwei anschließenden Wahlvertiefungen erweitern den Kernstoff; sie ersetzen weder betreute Hochschulpraxis noch ein vollständiges Mastercurriculum.

[M11 – Fortgeschrittene numerische Solver und Wellen](30-M11-L01.md) · [M12 – Verteiltes und beschleunigtes Rechnen](30-M12-L01.md)
