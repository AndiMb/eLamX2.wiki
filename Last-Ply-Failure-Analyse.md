## Hintergrund

Die Analyse des Versagens der letzten Lage ermöglicht eine Degradationsanalyse durch aufeinanderfolgende Berechnungen der [[Klassischen Laminattheorie|Klassische Laminattheorie]]. Ziel ist es, die potentielle Restfestigkeit eines Laminats nach dem Versagen einzelner Lagen zu bewerten.

## Analyseverfahren

Das allgemeine Verfahren ist in dem nachstehenden Flussdiagramm dargestellt.

Darauf aufbauend wird im Folgenden der iterative Analyseprozess erläutert. Dabei wird das Flussdiagramm durch römische Ziffern in Form von grünen Punkten gekennzeichnet.

[[images/Last_Ply_Failure_Analysis_Flowchart.png|Last ply failure analysis flowchart]]

### I - Eingangsdaten

Ziel der Analyse des Versagens der letzten Lage ist es, die Festigkeit eines Laminats nach dem sequentiellen Versagen einzelner Lagen zu bestimmen. Als Eingabedaten werden daher ein Laminat und ein Lastfall benötigt. Zusätzlich können optionale Einstellungen definiert werden, die im Folgenden erläutert werden.

#### Erforderliche Eingaben

Um eine Analyse des Versagens der letzten Lage durchführen zu können, muss ein Laminat definiert werden. Um die volle Funktionalität zu gewährleisten, muss ein Versagenskriterium verwendet werden, das eine Unterscheidung der Versagensarten ermöglicht. Eine vorgeschlagene Option ist das [[Failure Mode Concept (FMC) Kriterium]].

Außerdem muss ein Lastfall durch Schnittkräfte und Momente definiert werden:

```math
\left[\begin{array}{c}
  n_x \\
  n_y \\
  n_{xy} \\
  m_x \\
  m_y \\
  m_{xy}
\end{array}
\right] \ ,
```

der als Ultimate Load (UL) Last angenommen wird.

#### Optionale Eingabedaten

Als optionale Eingaben können die folgenden Parameter und Einstellungen definiert werden:

* Bruchlastfaktor $`j_{A}`$ (Voreinstellung: 1.0),
* Degradationsfaktor $`f_{deg}`$ (Voreinstellung: 1.0E-6),
* Maximal zulässige Dehnung $`\varepsilon_{Allow}`$ (Voreinstellung: 0,003),
* Option, ob alle Steifigkeitswerte bei Faserausfall degradiert werden (Voreinstellung: true).

### II - Iterative CLT-Analyse

Basierend auf dem definierten Laminat und Lastfall wird eine iterative [[CLT|Classical Laminate Theory]]-Analyse durchgeführt. Für die erste Iteration ($`i = 0`$) wird das unberührte Laminat angenommen. Bei den folgenden Iterationen ($`i \geq 1`$) kann das Laminat aufgrund eines vorangegangenen Versagens degradiert sein, wie im Folgenden erläutert.

### III - Ergebnis der CLT-Analyse

Aus jeder [[CLT|Classical Laminate Theory]]-Analyse $`i`$ werden die folgenden Ergebnisse für die Versagensbewertung und die Bestimmung der resultierenden Reservefaktoren verwendet:

* Mindestreservefaktor $`RF_{min,i}`$ in der kritischen Schicht $`j_{crit}`$, bestimmt als Minimum über alle Schichten $`j`$ $`\left(RF_{min,i} = RF_{j_{crit}} = \min\limits_{j} \left(RF_{j}\right)\right)`$.
* Maximale absolute Dehnung $`\varepsilon_{Abs,i}`$, bestimmt als maximale Dehnung in Faserrichtung über alle Schichten $`j`$, unter Berücksichtigung der Ober- und Unterseite der Schicht: $`\varepsilon_{Abs,i} = \max\left(\left\vert \max\limits_{j} \left\vert \varepsilon_{\parallel,j}^{top} \right\vert \right\vert, \left\vert \max\limits_{j} \left\vert \varepsilon_{\parallel,j}^{bottom} \right\vert \right\vert\right)`$.
* Die Ausfallart bezieht sich auf den Mindestreservefaktor $`RF_{min,i}`$.

Dabei wird der Mindestreservefaktor durch eine Schleife über die Schichten, beginnend mit der ersten Schicht $`j = 1`$, ermittelt. Daher wird bei mehreren Schichten mit identischen Reservefaktoren in der Regel die Schicht mit der kleineren Schichtnummer als kritische Schicht $`j_{crit}`$ erkannt. Dies kann der Fall sein, wenn ein symmetrisches Laminat nur in der Ebene belastet wird, es sei denn, die numerische Genauigkeit führt zu geringfügig unterschiedlichen Werten in Bezug auf die Maschinengenauigkeit.

### IV - Abbruchkriterium

Die iterative CLT-Analyse wird auf der Grundlage der folgenden Abbruchkriterien beendet.

1. Die Versagensart in der kritischen Schicht $`j_{crit}`$ ist Faserversagen und die kritische Schicht $`j_{crit}`$ ist bereits in früheren Iterationen durch Faserversagen degradiert worden.
2. Die kritische Schicht $`j_{crit}`$ versagt zwischen den Fasern, und die kritische Schicht $`j_{crit}`$ wurde bereits in früheren Iterationen durch ein Versagen zwischen den Fasern geschädigt.
3. Die Versagensart an der kritischen Schicht $`j_{crit}`$ ist allgemeines Materialversagen, und die kritische Schicht $`j_{crit}`$ wurde bereits in früheren Iterationen entweder durch Faser- oder durch Interfaserversagen geschädigt.
4. Die Anzahl der Iterationen ist das Zweifache der Anzahl der Schichten.

Wenn eines der Abbruchkriterien erfüllt ist, ist die Analyse des Versagens der letzten Lage abgeschlossen.

### V - Dehnungsreservefaktor

Der Dehnungsreservefaktor $`RF_{\varepsilon}`$ gibt den Reservefaktor auf der Grundlage der maximal zulässigen Dehnung und der [Ergebnisse der CLT-Analyse](#iii---ergebnis-der-clt-analyse) bei der aktuellen Iteration $`i`$ an. Sie wird beim ersten Mal festgelegt, wenn $`RF_{min,i} \geq 1`$ erfüllt und wird in den folgenden Iterationen nicht mehr überschrieben:

```math
RF_{\varepsilon} = \frac{\varepsilon_{Allow}}{\varepsilon_{Abs,i}} \ .
```

### VI - Bestimmung der Versagensart

Je nach Versagensart werden die Steifigkeiten der kritischen Schicht $`j_{crit}`$ herabgesetzt und der jeweilige Reservefaktor festgelegt.

Wird ein Gesamtversagenskriterium verwendet, das keine Unterscheidung verschiedener Versagensarten zulässt (z. B. Tsai-Wu), wird als Versagensart allgemeines Materialversagen angenommen.

### VII - Reservefaktor beim ersten Faserbruch

Beim ersten Auftreten eines Faserbruchs wird der Reservefaktor beim ersten Faserbruch festgelegt:

```math
RF_{first\_FF} = RF_{min,i} \ .
```

Einmal festgelegt, wird $`RF_{first\_FF}`$ in nachfolgenden Iterationen nicht mehr aktualisiert.

### VIII - Reservefaktor bei erstem Zwischenfaserbruch

Beim ersten Auftreten eines Zwischenfaserbruchs wird der Reservefaktor für den ersten Zwischenfaserbruch festgelegt

```math
RF_{first\_IFF} = RF_{min,i} \cdot j_{A} \ ,
```

unter Berücksichtigung des Ultimate Load Lastfaktors $`j_{A}`$. Unter der Annahme, dass die Analyse des Versagens der letzten Lage für die Tragfähigkeit durchgeführt wird (vgl. [Eingabedaten](#i---eingangsdaten)), wird der Reservefaktor um den Faktor $`j_{A}`$ erhöht, unter der Annahme, dass ein Versagen zwischen den Fasern oberhalb Limit Load auftreten darf.

Einmal gesetzt, wird $`RF_{first\_IFF}`$ in nachfolgenden Iterationen nicht mehr aktualisiert.

### IX - Degradation der Steifigkeiten aufgrund Faserbruch

Im Falle eines Faserbruchs wird der jeweilige Steifigkeitswert der Schicht in Faserrichtung um den Degradationsfaktor $`f_{deg}`$ reduziert:

* Elastizitätsmodul in Faserrichtung: $`E_{\parallel}^{deg} = E_{\parallel} \cdot f_{deg}`$.

Wenn die Option zum Abbau aller Steifigkeitswerte bei Faserbruch (siehe [Eingabedaten](#i---eingangsdaten)) aktiv ist, werden auch die Steifigkeitswerte senkrecht zur Faserrichtung abgebaut:

* Elastizitätsmodul senkrecht zur Faserrichtung: $`E_{\perp}^{deg} = E_{\perp} \cdot f_{deg}`$,
* Schermodul: $`G_{\parallel \perp}^{deg} = G_{\parallel \perp} \cdot f_{deg}`$.

Der/die reduzierte(n) Steifigkeitswert(e), gekennzeichnet durch den hochgestellten Index $`^{deg}`$, werden dann für die jeweilige Schicht in den nachfolgenden Iterationen verwendet.

### X - Degradation der Steifigkeitswerte bei Zwischenfaserbruch

Im Falle eines Zwischenfaserbruchs werden die jeweiligen Steifigkeitswerte der Schicht senkrecht zur Faserrichtung um den Degradationsfaktor $`f_{deg}`$ verringert:

* Elastizitätsmodul senkrecht zur Faserrichtung: $`E_{\perp}^{deg} = E_{\perp} \cdot f_{deg}`$,
* Schermodul: $`G_{\parallel \perp}^{deg} = G_{\parallel \perp} \cdot f_{deg}`$.

Der/die reduzierte(n) Steifigkeitswert(e), gekennzeichnet durch den hochgestellten Index $`^{deg}`$, werden dann für die jeweilige Schicht in den nachfolgenden Iterationen verwendet.

### XI - Degradation der Steifigkeit aufgrund allgemeinen Materialversagens

Wird ein Pauschalkriterium verwendet, das keine Unterscheidung verschiedener Versagensarten zulässt (z. B. Tsai-Wu), so wird als Versagensart allgemeines Materialversagen angenommen. In diesem Fall werden alle jeweiligen Steifigkeitswerte der Schicht um den Degradationsfaktor $`f_{deg}`$ reduziert:

* Elastizitätsmodul in Faserrichtung: $`E_{\parallel}^{deg} = E_{\parallel} \cdot f_{deg}`$,
* Elastizitätsmodul senkrecht zur Faserrichtung: $`E_{\perp}^{deg} = E_{\perp} \cdot f_{deg}`$,
* Schermodul: $`G_{\parallel \perp}^{deg} = G_{\parallel \perp} \cdot f_{deg}`$.

Der/die reduzierte(n) Steifigkeitswert(e), gekennzeichnet durch den hochgestellten Index $`^{deg}`$, werden dann für die jeweilige Schicht in den nachfolgenden Iterationen verwendet.

### XII - Überschreitungsfaktor

Der Überschreitungsfaktor wird als Maximalwert aller Mindestreservefaktoren $`RF_{min,i}`$ über alle Iterationen bestimmt:

```math
EF_{LPF} = \max\limits_{i} \left( RF_{min,i} \right) \ .
```

### XIII - Ende der Analyse des Versagens der letzten Lage

Nach Erreichen eines der [Abbruchkriterien](#iv---abbruchkriterium) ist die Analyse der letzten Lage beendet.
