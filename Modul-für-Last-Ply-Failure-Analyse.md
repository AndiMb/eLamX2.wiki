## Allgemein

Dieses Modul ermöglicht die Durchführung einer Analyse des Versagens der letzten Lage, wie im entsprechenden [[Theorieteil|Last-Ply-Failure-Analyse]] beschrieben. Seine Verwendung wird in den folgenden Abschnitten beschrieben.

## Aufbau

Die nachfolgende Abbildung gibt einen Überblick über die Benutzeroberfläche des Moduls. Die einzelnen rot markierten Bereiche werden im Folgenden erläutert.

[[images/last-ply-failure-analysis_module.png|Modul für Last-Ply-Failure-Analyse]]

### 1 - Eingabedaten

Als Lasten können Schnittkräfte und Momente vorgegeben werden. Entsprechend der [[Klassischen Laminattheorie|Klassische Laminattheorie]] gilt für mechanische Lasten und Verformungen

```math
{\left(\begin{array}
  \ \underline{n} \\
  \underline{m}
\end{array}\right)}_{mech} = 
\left[\begin{array}
  \ \mathbf{A} & \mathbf{B} \\
  \mathbf{B} & \mathbf{D}
\end{array}\right]
\left(\begin{array}
  \ \underline{\varepsilon} \\
  \underline{\kappa}
\end{array}\right)
```

Wie im [[Theorieteil|Last-Ply-Failure-Analyse]] beschrieben, werden die Lasten als Ultimate Load Lasten (UL) interpretiert.

### 2 - Button Berechne

Durch Drücken des Buttons _Berechne_ wird die [[Last-Ply-Failure-Analyse]] ausgeführt.

Es ist zu beachten, dass die Ergebnisse nicht automatisch aktualisiert werden, wenn die Eingabedaten geändert werden. In diesem Fall werden die Ergebnisansichten ohne Daten initialisiert und es muss eine neue Berechnung durch Drücken des Buttons _Berechne_ durchgeführt werden.

### 3 - Expertenbereich

Der Expertenbereich ermöglicht es, Einstellungen für fortgeschrittene Benutzer zu definieren.

In diesem Bereich kann definiert werden:

* der Ultimate-Load-Faktor $`j_{A}`$ (Standard: 1,0),
* der Degradationsfaktor $`f_{deg}`$, der für die Degradation der Steifigkeitseigenschaften im Falle eines Matrix- oder Faserbruchs verwendet wird (Voreinstellung: 1,0E-6),
* die maximal zulässige Dehnung $`\varepsilon_{Allow}`$ (Voreinstellung: 0,003).

Als zusätzliche Option erlaubt die Checkbox _reduziere alle Steifigkeiten bei Faserbruch_ die Reduktion aller Steifigkeiten bei Faserbruch zu (de)aktivieren. Wenn diese Option aktiviert ist, werden alle Steifigkeitswerte im Falle eines Faserbruchs reduziert. Dies führt zu eher konservativen Ergebnissen bei der Analyse des Versagens der letzten Lage und ist daher als Standardoption in eLamX² eingestellt. Details sind im [[Theorieteil|Last-Ply-Failure-Analyse#ix---degradation-der-steifigkeiten-aufgrund-faserbruch]] erläutert.

### 4 - Ergebnisse

Die Ergebnisse der Last-Ply-Failure-Analyse werden in den entsprechenden Ansichten und Diagrammen entsprechend untenstehender Erläuterung dargestellt.

#### 4a - Übersicht der Iterationsergebnisse

Dieser Abschnitt beinhaltet Informationen über die Ergebnisse des aktuellen Iterationsschritts. Es werden folgende Informationen ausgegeben:

* Iteration: Nummer der aktuellen Iteration (beginnend bei Null für den Iterationsschritt mit ungeschädigtem Laminat).
* Lagennummer: Nummer der Lage mit minimalem Reservefaktor im aktuellen Iterationsschritt (siehe Details zu $`j_{crit}`$ im [[Theorieteil|Last-Ply-Failure-Analyse#iii---ergebnis-der-clt-analyse]]).
* RF<sub>iteration</sub>: Minimaler Reservefaktor des aktuellen Iterationsschritts (siehe Details zu $`RF_{min,i}`$ im [[Theorieteil|Last-Ply-Failure-Analyse#iii---ergebnis-der-clt-analyse]]).
* Versagenstyp: Abkürzung des Versagenstyp des entsprechenden minimalen Reservefaktors des aktuellen Iterationsschritts (FB: Faserbruch, ZFB: Zwischenfaserbruch, AMV: Allgemeines Materialversagen - siehe Hinweise im [[Theorieteil|Last-Ply-Failure-Analyse#vi---bestimmung-der-versagensart]]).

#### 4b - Minimaler Reservefaktor über Iterationsschritten

In diesem Fesnterteil ist der Verlauf des minimalen Reservefaktors RF<sub>iteration</sub> (Details siehe [[Theorieteil|Last-Ply-Failure-Analyse#iii---ergebnis-der-clt-analyse]]) über den Iterationsschritten in Form eines Diagramms dargestellt. Wie [oben](#4a---übersicht-der-iterationsergebnisse) erläutert, beginnt die Iterationsnummerierung bei Null für den ersten Iterationsschritt mit einem ungeschädigten Laminat.

Der aktuell ausgewählte Iterationsschritt, dessen Detailergebnisse in der [Übersicht der Iterationsergebnisse](#4a---übersicht-der-iterationsergebnisse) aufgelistet sind, wird durch einen roten Punkt im Diagramm hervorgehoben.

#### 4c - Tabellarische Darstellung der Lageninformationen

In der Ergebnistabelle sind Details zum aktuellen Iterationsschritt auf Lagenebene im lokalen Koordinatensystem der unidirektionalen Einzelschicht aufgeführt. Für jede Lage werden folgende Informationen angegeben:

* Lagennummer,
* Lagenname,
* Winkel,
* $`z`$-Koordinate der Mittenebene,
* $`z`$-Koordinate der Ober- und Unterseite,
* Spannung in Faserrichtung $`\sigma_{\parallel}`$ an Ober- und Unterseite,
* Spannung senkrecht zu Faserrichtung $`\sigma_{\perp}`$ an Ober- und Unterseite,
* Schubspannung $`\tau_{\parallel\perp}`$ an Ober- und Unterseite,
* Versagenskriterium,
* Minimaler Reservefaktor der Lage $`RF_{min}`$ an Ober- und Unterseite,
* Versagensart an Ober- und Unterseite der Lage.

Lagen, die im aktuellen Iterationsschritt versagt haben werden in roter oder oranger Farbe hervorgehoben. Die Bedeutung des verwendeten Farbschemas ist nachfolgend erläutert.

##### Farbschema für Zeilenhervorhebung

Zur Visualisierung der versagten Lagen in jedem Iterationsschritt werden die Tabellenzeilen der versagten Lagen in rot oder orange hervorgehoben.

Eine rote Hervorhebung wird für Faserversagen verwendet, eine orange Hervorhebung steht für Matrixversagen. Dabei ist die erste Versagensart, die die Lage erfährt, ausschlaggebend. Unterschiedliche Rot- und Orangetöne werden zur visuellen Unterteilung der Lagenzeilen genutzt und haben keine weitere Bedeutung.

Nachfolgend sind einige Beispiele dargestellt:

_Lage 1 mit Faserversagen_

[[images/last-ply-failure-analysis_fiber_failure_1.png|Table coloring: fiber failure of layer 1]]

_Lagen 1, 4 und 5 mit Faserversagen; Lage 2 mit Matrixversagen_

[[images/last-ply-failure-analysis_fiber_failure+matrix_failure_2.png|Table coloring: fiber failure of layer 1, 4 and 5; matrix failure of layer 2]]

_Alle Lagen versagt: Lagen 1, 4, 5 und 8 aufgrund Faserversagen; Lagen 2, 3, 6 und 7 aufgrund Matrixversagen (als erster Versagenstyp)_

[[images/last-ply-failure-analysis_fiber_failure+matrix_failure_3.png|Table coloring: fiber failure of layer 1, 4, 5 and 8; matrix failure of layer 2, 3, 6 and 7]]

#### 4d - Button für vorigen Iterationsschritt

Mittels dieses Buttons werden die Ergebnisse des vorigen Iterationsschritts dargestellt.

#### 4e - Button für nächsten Iterationsschritt

Mittels dieses Buttons werden die Ergebnisse des nächsten Iterationsschritts dargestellt.
