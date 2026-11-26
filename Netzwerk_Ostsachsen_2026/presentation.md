<!--
author:   Ines Aubel; Florian Richter; Sebastian Zug; Martin Bertau; Jihad Hyadi

email:    sebastian.zug@informatik.tu-freiberg.de

version:  1.0.0

language: de

narrator: Deutsch Female

icon:     https://tu-freiberg.de/sites/default/files/styles/large_xl/public/2024-06/Logo1.png?itok=DwUdy4lK

link:     style.css

@style
.flex-container {
    display: flex;
    flex-wrap: wrap;
    align-items: stretch;
    gap: 20px;
}

.flex-child {
    flex: 1;
    margin-right: 20px;
}

@media (max-width: 600px) {
    .flex-child {
        flex: 100%;
        margin-right: 0;
    }
}

.qr {
    text-align: center;
}
@end

@qr: <img class="qr" src="https://api.qrserver.com/v1/create-qr-code/?size=220x220&data=@0" alt="QR-Code für @0" width="220" height="220">

-->

[![LiaScript](https://raw.githubusercontent.com/LiaScript/LiaScript/master/badges/course.svg)](https://liascript.github.io/course/?https://raw.githubusercontent.com/IfI-MyRemoteMINT/Presentations/main/Netzwerk_Ostsachsen_2026/presentation.md#1)

# MyRemoteMINT

Eigene Labore für Schülerinnen und Schüler im ländlichen Raum
------------------------------------------------------------

<section class="flex-container" style="align-items: center;">

<div class="flex-child" style="flex: 1.3; min-width: 300px;">

![Remote-Labor-Stationen im RoboLab der TU Bergakademie Freiberg](./robolab_stationen.jpg)<!-- style="width: 100%; max-height: 50vh; object-fit: contain;" -->

</div>

<div class="flex-child" style="min-width: 250px;">

__Dr. Ines Aubel__ \
Institut für Technische Chemie

__Florian Richter__ \
Projektmitarbeiter MyRemoteMINT

TU Bergakademie Freiberg

<!-- style="font-size: 0.85em;" -->
Projektleitung: Prof. Dr. Sebastian Zug (Institut für Informatik) und Prof. Dr. Martin Bertau (Institut für Technische Chemie)

---

Netzwerkveranstaltung \
„Digitale Schule Sachsen“ – Ostsachsen \
Hochschule Zittau/Görlitz \
2. Dezember 2026

</div>

</section>

---

> Gefördert in der Initiative Digitale Schule Sachsen, Laufzeit Juli 2026 bis Juni 2028. Dieser Vortrag ist eine Open Educational Resource (OER) unter [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de): https://github.com/IfI-MyRemoteMINT/Presentations

## Was ist ein Remote-Labor?

> Ein __echtes Experiment__, das __über das Internet gesteuert__ wird. Lernende stellen Parameter ein oder schreiben ein Programm, das reale Gerät führt es aus. Kamerabild und Messdaten zeigen, was wirklich passiert, mit Messfehlern und Störungen.

<!-- data-type="none" -->
| 1. Link öffnen                                         | 2. Eingreifen                                                      | 3. Beobachten                                             |
| ------------------------------------------------------ | ------------------------------------------------------------------ | --------------------------------------------------------- |
| Ein Browser genügt. Keine Installation, keine Anmeldung. | Parameter ändern oder Code schreiben und auf das Gerät laden.    | Live-Kamera und echte Messwerte zeigen das Ergebnis.      |

![Calliope-mini-Labor in Edrys lite](./edrys_calliope.jpg "Calliope-mini-Labor in Edrys lite: MicroPython-Editor, Terminal und Kamerabild der echten Station in einem Browserfenster")

## Zwischen Film, Simulation und Laborbank

<!-- data-type="none" -->
| Frage                     | Film                       | Simulation            | __Remote-Labor__                    | Reales Labor              |
| ------------------------- | -------------------------- | --------------------- | ----------------------------------- | ------------------------- |
| Was erleben Lernende?     | fremdes Experiment ansehen | idealisiertes Modell  | __echtes Gerät aus der Ferne__      | echtes Gerät in der Hand  |
| Echte Messdaten?          | vorgeführt                 | nein, nur das Modell  | __ja, mit Messfehlern__             | ja, mit Messfehlern       |
| Selbst eingreifen?        | nein                       | Parameter ändern      | __Parameter und Programme__         | aufbauen, verdrahten      |
| Wann und wo?              | jederzeit, überall         | jederzeit, überall    | __jederzeit, überall__              | Fachraum, Unterrichtszeit |
| Kosten, Sicherheit        | gering                     | gering                | __ein Gerät für viele__             | Ausstattung, Aufsicht     |

    {{1}}
<section>

> Remote-Labore verbinden die __Echtheit des Labors__ mit der __Verfügbarkeit der Simulation__. Sie ersetzen nichts, sie schließen die Lücke.

__im Simulator vorbereiten__ → __am Remote-Labor prüfen__ → __selbst experimentieren__

</section>

## Das Projekt: drei Formate, ein Netzwerk

<!-- data-type="none" -->
| Format                                  | Wer betreibt das Labor?                     | Wofür?                                                                                           |
| --------------------------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| __1. Zentrale Labore__                  | TU Bergakademie Freiberg                    | spezialisierte Experimente, die über Lehrplan und Ausstattung einer Schule hinausgehen          |
| __2. Labore an Schulen__                | Lehrkräfte gemeinsam mit Lernenden          | Unterricht, AGs und Projekte, auf Wunsch auch für andere Schulen geöffnet                        |
| __3. Individuelle Labore__              | Schülerinnen und Schüler                    | in Workshops entstehen eigene __LabSets__ für eigene Fragen, zu Hause oder als BELL              |

    {{1}}
<section>

> Alle drei Formate nutzen __dieselbe Technik (Edrys lite)__ und teilen offene Materialien unter __CC BY 4.0__. So entsteht ein verteiltes Labor-Netzwerk: Schulen betreiben eigene Labore, nutzen die Angebote anderer und lernen voneinander.

</section>

### Vier Fächer, vier Stufen

<!-- data-type="none" -->
| Fach       | Beispiele für Remote-Labore und LabSets              |
| ---------- | ---------------------------------------------------- |
| Informatik | Calliope mini, Arduino, Roboter                      |
| Physik     | Kennlinien, Distanzmessung, AD-Wandlung              |
| Chemie     | Elektrochemie, Titration, Spektroskopie              |
| Biologie   | Umweltsensorik, Gewächshaus                          |

    {{1}}
<section>

__Abgeglichen mit den sächsischen Lehrplänen__ (Oberschule, Gymnasium, Berufliches Gymnasium). Nicht jedes Labor heißt programmieren, dieselbe Hardware trägt vier Stufen:

<!-- data-type="none" -->
| Stufe                            | Was die Lernenden tun                                        | Typische Klassen |
| -------------------------------- | ------------------------------------------------------------ | ---------------- |
| 1. Beobachten                    | Experiment starten, Live-Bild und Messwerte verfolgen        | 5–8              |
| 2. Messen und Auswerten          | Parameter variieren, Messreihen aufnehmen, Diagramme deuten  | 7–10             |
| 3. Programmieren und Modellieren | eigenen Code schreiben, Messung und Modell vergleichen       | 9–12             |
| 4. Gestalten                     | ein eigenes Experiment oder LabSet planen, bauen, freigeben  | 10–13            |

</section>

## Die Technik: Edrys lite

> Ein Labor ist eine __Textdatei__, die fertige __Module__ kombiniert: Anleitung, Code-Editor, Simulator, Kamerabild, Terminal. Die Browser verbinden sich direkt miteinander, __ohne Server und ohne Anmeldung__.

![Remote-Labor zur Distanzmessung in Edrys lite](./edrys_distanzlabor.jpg "Remote-Labor zur Distanzmessung: Code-Editor, Kamerabild, Terminal und Aufgaben in einem Browserfenster")

    {{1}}
<section>

<!-- data-type="none" -->
| Eine Station braucht ...                       | ... und keinen                        |
| ---------------------------------------------- | ------------------------------------- |
| einen Rechner mit Chrome oder Edge             | eigenen Server oder Cloud-Vertrag     |
| das Gerät per USB und eine Webcam              | Portfreigaben in der Firewall         |
| bei Bedarf Docker für die Programmierwerkzeuge | Installation auf den Schülergeräten   |

Ein Labor anpassen heißt Text bearbeiten, ein Labor weitergeben heißt eine Datei teilen. Damit können Schulen ihre Labore selbst betreiben.

</section>

## Gemeinsam mit 10 Partnerschulen

> MyRemoteMINT entwickelt nicht am Schreibtisch, sondern gemeinsam mit den Partnerschulen und in mehreren Runden.

<!-- data-type="none" -->
| Schritt                        | Stand / Was wir tun                                                           |
| ------------------------------ | ----------------------------------------------------------------------------- |
| __✓ Lehrpläne auswerten__      | MINT-Lehrpläne von OS, GY und BGY ausgewertet (abgeschlossen)                |
| __2. Bedarfe erheben__         | Fragebogen und Interview mit Lehrkräften an den Partnerschulen               |
| __3. Demo-Setups zeigen__      | Remote-Labore live vorführen und gemeinsam erproben                          |
| __4. Wirkung prüfen, teilen__  | Befragungen vor und nach der Arbeit mit den Laboren, Ergebnisse als OER teilen |

    {{1}}
<section>

__Ziele bis 2028:__ 15 OER, 25 Lehrkräfte im Netzwerk.

__Alles bleibt nach Projektende:__ OER bleiben frei verfügbar, LabSets bleiben an den Schulen, Workshops sollen in die Fortbildungen des LaSuB übergehen.

</section>

## Jetzt ausprobieren

Diese Stationen laufen dauerhaft im RoboLab der TU Bergakademie Freiberg. Einfach mit dem Smartphone oder Laptop öffnen.

<section class="flex-container">

<div class="flex-child" style="min-width: 200px;">

__Calliope-mini-Labor__ \
MicroPython und Sensoren, mit Simulator

@qr(https%3A%2F%2Fedrys-labs.github.io%2F%3F%2Fclassroom%2Fj83SVIVcOd5ARUtd)

[Labor öffnen](https://edrys-labs.github.io/?/classroom/j83SVIVcOd5ARUtd)

</div>

<div class="flex-child" style="min-width: 200px;">

__LED-Ring__ \
Interrupts und Timer

@qr(https%3A%2F%2Fedrys-labs.github.io%2F%3F%2Fclassroom%2FsEHRNUR9TnhA8wYs)

[Labor öffnen](https://edrys-labs.github.io/?/classroom/sEHRNUR9TnhA8wYs)

</div>

<div class="flex-child" style="min-width: 200px;">

__Dieser Vortrag__ \
zum Nachlesen

@qr(https%3A%2F%2Fliascript.github.io%2Fcourse%2F%3Fhttps%3A%2F%2Fraw.githubusercontent.com%2FIfI-MyRemoteMINT%2FPresentations%2Fmain%2FNetzwerk_Ostsachsen_2026%2Fpresentation.md)

[Vortrag öffnen](https://liascript.github.io/course/?https://raw.githubusercontent.com/IfI-MyRemoteMINT/Presentations/main/Netzwerk_Ostsachsen_2026/presentation.md)

</div>

</section>

> __Und mit einer ganzen Klasse?__ Eine Station kann immer nur eine Person gleichzeitig programmieren. Deshalb arbeiten die Lernenden zuerst im Simulator und gehen dann an die Station. Alle anderen schauen im Kamerabild zu.

## Ihre Ideen sind gefragt

> Die spannendsten Experimente liegen oft zwischen den Fächern. Wir suchen __Partnerschulen__ und Ideen für __fächerübergreifende Remote-Labore__.

Zum Beispiel:

- Ein Mikrocontroller misst den pH-Wert im Schulteich, Biologie deutet die Werte, Informatik wertet die Langzeitdaten aus.
- Ein Roboter pflegt das Gewächshaus, Licht und Feuchte steuern das Wachstum.
- Eine Titration läuft remote in der Chemie, die Messkurve entsteht im eigenen Programm.

    {{1}}
<section>

__Was wir ins Netzwerk einbringen können:__ Labore, die andere Schulen mitnutzen, Workshops zum Aufbau eigener LabSets und offene Materialien zum Weitergeben.

Welches Experiment verbindet für Sie mehrere Fächer?

[[___ ___ ___]]

> Sprechen Sie uns an, heute beim Gallery Walk oder per E-Mail.

</section>

## Kontakt und Links

<!-- data-type="none" -->
| Angebot                         | Link                                              |
| ------------------------------- | ------------------------------------------------- |
| Edrys lite und alle Labore      | https://edrys-labs.github.io                      |
| Quellcode der Module und Labore | https://github.com/edrys-labs                     |
| LiaScript für Begleitmaterial   | https://liascript.github.io                       |
| Dieser Vortrag                  | https://github.com/IfI-MyRemoteMINT/Presentations |

__Labore selbst starten__ (es entsteht jeweils ein neuer, eigener Klassenraum):

- [Arduino-Nano-ESP32-Labor](https://edrys-labs.github.io/?/deploy/https://raw.githubusercontent.com/IfI-MyRemoteMINT/Presentations/main/Netzwerk_Westsachsen_2026/esp32_lab_de.yaml)
- [Calliope-mini-Labor](https://edrys-labs.github.io/?/deploy/https://raw.githubusercontent.com/edrys-labs/lab-calliope-mini/main/lab_calliope_mini.yaml) (MicroPython, mit Simulator)

__Ansprechpartner an der TU Bergakademie Freiberg__

<!-- data-type="none" -->
| Name                     | Institut                                                   | E-Mail                                   |
| ------------------------ | ---------------------------------------------------------- | ---------------------------------------- |
| Prof. Dr. Sebastian Zug  | Institut für Informatik, Softwaretechnologie und Robotik   | sebastian.zug@informatik.tu-freiberg.de  |
| Prof. Dr. Martin Bertau  | Institut für Technische Chemie                             | martin.bertau@chemie.tu-freiberg.de      |

__Projektteam:__ Dr. Ines Aubel (Institut für Technische Chemie), Florian Richter, Jihad Hyadi
