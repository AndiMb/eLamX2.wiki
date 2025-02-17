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
