## Allgemein

Das Berechnungsmodul dient der Berechnung von Schnittlasten und Dehnungen sowie Spannungen innerhalb des spezifizierten Faserverbundlaminats nach der [[Klassische Laminattheorie|Klassischen Laminattheorie]] ([[1]](#1), [[2]](#2)). Um die Auswirkungen des Laminataufbaus auf die Besetzung der Steifigkeitsmatrix des Verbundes, die Querschnittsbelastungen bzw. -dehnungen und die Beanspruchungen der Schichten direkt berücksichtigen zu können, werden die Berechnungen automatisch aktualisiert. Unter anderem können auch hygrothermische Effekte berücksichtigt werden [[3]](#3).

Bei einer Berechnung wird das unten aufgeführte lineare Gleichungssystem mit dem Gauß'schen Eliminationsverfahren gelöst. Die berechneten Unbekannten werden in die Felder der inneren Lasten und Verformungen eingetragen. Darüber hinaus werden die Spannungen und Dehnungen in jeder Laminatschicht berechnet. Diese können im Teilfenster Schichtvariablen im lokalen Faserkoordinatensystem betrachtet werden.

## Aufbau

[[/images/calculation.png|Calculation window]]

### 1 - ABD-Matrix

Ausgehend von den Steifigkeitsmatrizen der einzelnen Schichten werden beim Aufruf des Moduls Berechnung die Membransteifigkeitsmatrix $`\mathbf{A}`$, die Kopplungssteifigkeitsmatrix $`\mathbf{B}`$ und die Biegesteifigkeitsmatrix $`\mathbf{D}`$ des Verbundes automatisch berechnet und innerhalb der $`\mathbf{ABD}`$-Matrix separat farblich dargestellt.

### 2 - Schnittlasten, Verformungen und hygrothermale Lasten

Als Lasten auf den definierten Verbund können Membranschnittkräfte und -momente sowie Dehnungen und Krümmungen angegeben werden. Für jede Koordinatenrichtung kann in den Eingabefeldern unter 2a und 2b entweder die Last oder die Verformung angegeben werden. Zusätzlich können in den Feldern im Fensterbereich 2c eine Temperaturdifferenz und die prozentuale Änderung der relativen Luftfeuchtigkeit angegeben werden. Nach der klassischen Laminattheorie gilt für mechanische und hygrothermische Belastungen und Verformungen folgendes

```math
{\left(\begin{array}{c}
  \underline{n} \\
  \underline{m}
\end{array}\right)}_{mech} = 
\left[\begin{array}{cc}
  \mathbf{A} & \mathbf{B} \\
  \mathbf{B} & \mathbf{D}
\end{array}\right]
\left(\begin{array}
  \ \underline{\varepsilon} \\
  \underline{\kappa}
\end{array}\right) - 
{\left(\begin{array}{c}
  \underline{n} \\
  \underline{m}
\end{array}\right)}_{hygrotherm}
```

Sollen keine Auswirkungen von hygrothermischen Lasten berücksichtigt werden, müssen die Felder Temperaturdifferenz und prozentuale Feuchtedifferenz mit den Werten Null gefüllt werden. Dies ist die Standardeinstellung im eLamX² Berechnungsmodul.

### 3 - hygrothermale Schnittlasten

An dieser Stelle werden die hygrothermalen Schnittlastenj, die sich aus der vorgegebenen Temperaturdifferenz und der prozentualen Änderung der relativen Luftfeuchte auf das gesamte Laminat ergeben, ausgegeben. Sie sind keine Eingabedaten. Die Auswahl der Checkboxen für mechanische Lasten und die daraus resultierenden Verformungen haben keinen Einfluss auf die hygrothermischen Schnittlasten. Sie ergeben sich aus den richtungsabhängigen Wärmeleitfähigkeiten und Quellkoeffizienten der einzelnen Schichten sowie deren Steifigkeitsmatrizen und der vorgegebenen Temperatur- und Feuchteunterschied.

### 4 - Button Spannungs- und Dehnungsverteilung

Über diesen Button können die Spannungs- und die Dehnungsverteilung innerhalb des Laminats in lokalen und globalen Koordinaten für die Koordinatenachsen der Laminatebene dargestellt werden. Die Ausgabe erfolgt lediglich qualitativ. Die angegebenen Koordinatenrichtungen beziehen sich auf die Faserwinkel, wobei der angegebene x-Wert die Größe in 0°-Richtung und der y-Wert die Größe in 90°-Richtung des Laminats widerspiegeln. Die Faserorientierungen der einzelnen Lagen sind durch die abgebildete Schraffur dargestellt. Horizontale Linien entsprechen dabei null Grad und vertikale Linien 90 Grad Faserwinkel. Liegen die Faserwinkel benachbarter Schichten sehr nah beieinander, erfolgt die Ausgabe der Schraffur in unterschiedlichen Farben.

[[/images/stressdistribution.png|Call 3D failure body of single layer]]

### 5 - Button Löschen

Die Betätigung des Buttons löscht die vorgegeben Lasten und die berechneten unbekannten Schnittlasten und Verzerrungen, sowie die berechnete Spannungsverteilung.

### 6 - Darstellung der Dehnungen und Krümmungen anhand einer quadratischen Platte

Mit diesem Button kann ein Fenster geöffnet werden, in dem die berechneten Dehnungen und Krümmungen an einer quadratischen Platte visualisiert werden. Dies dient dem besseren Verständnis gerade der Koppeleffekte innerhalb der ABD-Matrix.

[[/images/CLPT_3D_view_eps_kappa.png|3D displacement view]]

### 7 - Schichtgrößen im lokalen Faserkoordinatensystem

Nach einer Berechnung werden in diesem Teil des Fensters je nach Auswahl die Spannungen oder Dehnungen jeder Schicht des Verbundes berechnet. Die Auswertung erfolgt dabei jeweils an der Ober- und Unterseite der einzelnen Lage. Die Spannungen in jeder Schicht werden mit deren Festigkeiten verglichen und mittels des gewählten Versagenskriteriums ein Reservefaktor an Ober- und Unterseite der Schicht errechnet. Zusätzlich erfolgt die Angabe der zu erwartenden Versagensart hinsichtlich des gewählten Versagenskriteriums einer jeden Schicht.

[[/images/call_3d_failure_body_single_layer.png|Call 3D-failure body of single layer]]

<!-- Neben der Darstellung der Versagenskriterien über die Reservefaktoren lässt mit einem Rechtsklick auf eine Lage zusätzlich das Modul Versagenskriterien aufrufen und der Versagenskörper der einzelnen Schicht zusammen mit dem Spannungszustand im Spannungsraum darstellen (siehe Abbildung). Darin wird die aktuelle Beanspruchung der Verbundschicht als roter Punkt eingetragen. Liegt der berechnete Spannungsvektor innerhalb der ausgewählten Versagenskörper ist nur dessen Linie sichtbar. Damit wird sichtbar gemacht, welche Spannungskombination in jeder Schicht herrscht. -->

#### Formatierung des Reservefaktors

In der praktischen Anwendung kann es hilfreich sein, den Reservefaktor abzurunden, anstatt ihn mathematisch zu runden. Daher kann in den Formatierungsoptionen von eLamX² (Symbolleiste: _Werkzeuge_ - _Optionen_, Registerkarte: _Format_) eine Abrundungsoption für Reservefaktoren aktiviert werden, wie unten gezeigt.

[[/images/reserve_factor_formatting_options.png|Formatting options for reserve factor]]

Es ist zu beachten, dass eLamX² neu gestartet werden muss, um die Formatierungsänderungen vollständig zu übernehmen.

##### 1 - Formatierungsangabe

Wie für andere Werte kann auch für die Reservefaktoren ein individuelles Format definiert werden.

##### 2 - Abrundungsoption

Ist die Abrundungsoption über das entsprechende Kontrollkästchen aktiviert, wird der Reservefaktor auf der letzten Dezimalstelle gegen Null gerundet. Ist diese Option deaktiviert, wird standardmäßig eine mathematische Rundung vorgenommen.

## Laminatinformationen/Ingenieurskonstanten

[[/images/laminate_information.png|Call laminate information]]

Diese Fenster kann durch einen Rechtsklick auf ein Laminat und anschließende Auswahl von Ingenieurskonstanten geöffnet werden.

### 1 - ABD-Matrix

Aus den Steifigkeitsmatrizen der einzelnen Schichten werden beim Aufruf des Berechnungsmoduls automatisch die Membransteifigkeitsmatrix $`\mathbf{A}`$, die Kopplungssteifigkeitsmatrix $`\mathbf{B}`$ und die Biegesteifigkeitsmatrix $`\mathbf{D}`$ des Verbundes berechnet und innerhalb der $`\mathbf{ABD}`$-Matrix separat farbig dargestellt. Diese Matrix wird in Form einer Tabelle dargestellt, so dass alle Werte herauskopiert werden können.

### 2 - Nachgiebigkeitsmatrix des Verbundes

Hier wird die Inverse der Steifigkeitsmatrix des Laminats angezeigt. Es kann sein, dass bei symmetrischen Laminaten die Terme der inversen Kopplungssteifigkeitsmatrix ($`\mathbf{b}`$) von Null verschieden, aber sehr klein sind. Dies resultiert aus numerischen Ungenauigkeiten bei der Berechnung mit doppelter Genauigkeit innerhalb des Programms. Diese Matrix wird in Form einer Tabelle dargestellt, so dass alle Werte herauskopiert werden können.

### 3 - Ingenieurskonstanten des Mehrschichtverbundes

Die technischen Konstanten des Mehrschichtverbundes werden ebenfalls automatisch nach [[2]](#2) für Membran- und Biegebelastungen berechnet. Dies geschieht sowohl mit als auch ohne Berücksichtigung der Querkontraktionsbehinderung (QKB). Bei asymmetrischen Laminaten, bei denen eine Kopplung zwischen Membran- und Biegeverformung besteht, sind die auf diese Weise ermittelten technischen Konstanten von geringem Nutzen und sollten mit Vorsicht verwendet werden.

### 4 - Ausdehnungskoeffizienten des Mehrschichtverbundes für Wärme und Feuchte

In diesem Teil des Fensters werden die Wärmeausdehnungskoeffizienten $\alpha^T_i$ und die Quellungskoeffizienten $\beta_i$ des Gesamtverbundes entsprechend dem für die Angabe der Werte der einzelnen Schicht gewählten Einheitensystem ausgegeben. Auch hier gilt die Definition nach [[2]](#2) und damit

```math
 {\left(
  \begin{array}{c}
     \epsilon_x \\
     \epsilon_y \\
     \gamma_{xy}
  \end{array}
 \right)}_{T+H} =
 \Delta T
 \left(
  \begin{array}{c}
     \alpha^T_x \\
     \alpha^T_y \\
     \alpha^T_{xy}
  \end{array}
 \right) +
 \Delta c
 \left(
  \begin{array}{c}
     \beta_x \\
     \beta_y \\
     \beta_{xy}
  \end{array}
 \right)
```

### 5 - Dimensionslose Parameter

Dieser Teil des Fensters zeigt die nichtdimensionalen Parameter an, die auf der $`\mathbf{D}`$-Matrix basieren und die Seydel'schen Orthotropieparameter darstellen

```math
\beta_{D} = \frac{D_{12} + 2 \cdot D_{66}}{\sqrt{D_{11} \cdot D_{22}}} \ ,
```

der Querkontraktionsparameter

```math
\nu_{D} = \frac{D_{12}}{\sqrt{D_{11} \cdot D_{22}}} \ ,
```

und die Anisotropieparameter

```math
\gamma_{D} = \frac{D_{16}}{\sqrt[4]{D_{11}^{3} \cdot D_{22}}} \ ,
```

```math
\delta_{D} = \frac{D_{26}}{\sqrt[4]{D_{11} \cdot D_{22}^{3}}} \ .
```

## Anmerkungen zu den Ingenieurskonstanten

Die technischen Konstanten können für zwei Arten von Spannungen bestimmt werden. Erstens für eine Membranspannung und zweitens unter einer Biegespannung. Für beide ist dies mit und ohne Querkontraktionseinschränkung möglich.

Die Vorgehensweise wird in Anlehnung an die Ausführungen in [[2]](#2) für symmetrische Laminate erläutert. Für den Membranzustand wird nur die $`\mathbf{A}`$-Matrix aus der $`\mathbf{ABD}`$-Matrix verwendet


```math
 \left(
  \begin{array}{c}
     n \\
     m 
  \end{array}
 \right) =
 \left[
  \begin{array}{cc}
     \ \mathbf{A} & \mathbf{B} \\
     \mathbf{B} & \mathbf{D} 
  \end{array}
 \right]
 \left(
  \begin{array}{c}
     \epsilon \\
     \kappa 
  \end{array}
 \right)
```

was für symmetrische Laminate zulässig ist ($`\mathbf{B} = 0`$). Daraus ergibt sich

```math
\begin{equation}
 \left(
  \begin{array}{c}
     n_x \\
     n_y \\
     n_{xy} 
  \end{array}
 \right) =
 \left[
  \begin{array}{ccc}
     A_{11} & A_{12} & A_{16} \\
     A_{21} & A_{22} & A_{26} \\
     A_{61} & A_{62} & A_{66}
  \end{array}
 \right]
 \left(
  \begin{array}{c}
     \epsilon_{x} \\
     \epsilon_{y} \\
     \gamma_{xy} 
  \end{array}
 \right)
\end{equation}
```

Ziel ist es nun, eine Gleichung für die Spannung $\sigma_{x}$ zu finden, die dem einachsigen Elastizitätsgesetz $\sigma = E \epsilon$ entspricht. Zu diesem Zweck wird die Gleichung durch die Gesamtdicke des Laminats geteilt. Dies entspricht einer Homogenisierung des Materials und man erhält

```math
\begin{equation}
 \left(
  \begin{array}{c}
     \sigma_x \\
     \sigma_y \\
     \tau_{xy} 
  \end{array}
 \right) = \frac{1}{t_{ges}}
 \left[
  \begin{array}{ccc}
     A_{11} & A_{12} & A_{16} \\
     A_{21} & A_{22} & A_{26} \\
     A_{61} & A_{62} & A_{66}
  \end{array}
 \right]
 \left(
  \begin{array}{c}
     \epsilon_{x} \\
     \epsilon_{y} \\
     \gamma_{xy} 
  \end{array}
 \right) \ .
\end{equation}
```

Diese Gleichung entspricht einer einzelnen anisotropen Schicht über die gesamte Dicke. Um nun auf eine Gleichung entsprechend des einachsigen Elastizitätsgesetz zu kommen, gibt es zwei Wege. Zum einen werden $\epsilon_{y}$ und $\gamma_{xy}$ null gesetzt, was einer Querkontraktionsbehinderung entspricht, und man erhält folgende Gleichungen:

```math
 \left(
  \begin{array}{c}
     \sigma_x \\
     \sigma_y \\
     \tau_{xy} 
  \end{array}
 \right) = \frac{1}{t_{ges}}
 \left[
  \begin{array}{ccc}
     A_{11} & A_{12} & A_{16} \\
     A_{21} & A_{22} & A_{26} \\
     A_{61} & A_{62} & A_{66}
  \end{array}
 \right]
 \left(
  \begin{array}{c}
     \epsilon_{x} \\
     0 \\
     0 
  \end{array}
 \right) \ .
```

```math
 \sigma_x = \frac{A_{11}}{t_{ges}}\epsilon_{x}
```

m einen Elastizitätsmodul ohne Querkontraktionshindernis zu erhalten, muss die Gleichung transformiert und $\sigma_{y}$ und $\tau_{xy}$ auf Null gesetzt werden.

```math
 \left(
  \begin{array}{c}
     \epsilon_{x} \\
     \epsilon_{y} \\
     \gamma_{xy} 
  \end{array}
 \right)
  = t_{ges}
 \left[
  \begin{array}{ccc}
     A_{11} & A_{12} & A_{16} \\
     A_{21} & A_{22} & A_{26} \\
     A_{61} & A_{62} & A_{66}
  \end{array}
 \right]^{-1}
\left(
  \begin{array}{c}
     \sigma_x \\
     0 \\
     0 
  \end{array}
 \right)
```

```math
 \sigma_x = \frac{1}{(A^{-1})_{11} \cdot t_{ges}}\epsilon_{x}
```

Alle technischen Konstanten können nun auf diese Weise bestimmt werden. Die Konstanten ohne Querkontraktionsbehinderung ergeben sich zu:

```math
\begin{array}
 \ E_x      & = & \frac{1}{(A^{-1})_{11} \cdot t_{ges}} \\
 E_y      & = & \frac{1}{(A^{-1})_{22} \cdot t_{ges}} \\
 G_{xy}   & = & \frac{1}{(A^{-1})_{66} \cdot t_{ges}} \\
 \nu_{xy} & = & -\frac{(A^{-1})_{12}}{(A^{-1})_{11}} \\
 \nu_{yx} & = & -\frac{(A^{-1})_{12}}{(A^{-1})_{22}}
\end{array}
```

Die Konstanten mit Querkontraktionsbehinderung ergeben sich:

```math
\begin{array}
 \ E_x      & = & \frac{A_{11}}{t_{ges}} \\
 E_y      & = & \frac{A_{22}}{t_{ges}} \\
 G_{xy}   & = & \frac{A_{66}}{t_{ges}} \\
\end{array}
```

Wenn eine Querkontraktionsbehinderung berücksichtigt wird, sind Querkontraktionszahlen nicht sinnvoll und werden daher nicht angegeben.

Diese homogenisierten Materialparameter sind nur für Membranlasten zulässig. Für die Biegung ist ein äquivalentes Verfahren mit der $`\mathbf{D}`$-Matrix erforderlich, da die Schichtlage im Gegensatz zu den Membranspannungen einen großen Einfluss auf die Biegespannungen hat. Die Herleitung der Berechnungsvorschrift ist aus [[2]](#2) entnommen.

Für die Biegung wird die Analogie zum Balken verwendet. Da die Laminatplatte einen rechteckigen Querschnitt hat, wird sie mit dem Biegeelastizitätsgesetz eines rechteckigen Balkens verglichen und es gilt Folgendes:

```math
 M = -EI \cdot w'' = - E \frac{b t^3}{12} \cdot w'' \rightarrow m = -E \frac{t^3}{12} \cdot w'' \ .
```

Zudem gilt $w'' = -\kappa$.

Für die Laminatplatte werden die Biegespannungen durch die $`\mathbf{D}`$-Matrix beschrieben.

```math
 \left(
  \begin{array}{c}
     m_x \\
     m_y \\
     m_{xy} 
  \end{array}
 \right) =
 \left[
  \begin{array}{ccc}
     D_{11} & D_{12} & D_{16} \\
     D_{21} & D_{22} & D_{26} \\
     D_{61} & D_{62} & D_{66}
  \end{array}
 \right]
 \left(
  \begin{array}{c}
     \kappa_{x} \\
     \kappa_{y} \\
     \kappa_{xy} 
  \end{array}
 \right)
```

Nun ist das Verfahren äquivalent zur Membranspannung. Unter der Annahme einer Querkontraktionsbeschränkung (in diesem Fall eine Querkrümmungsbeschränkung) ergibt sich folgendes:

```math
 \left(
  \begin{array}{c}
     m_x \\
     m_y \\
     m_{xy} 
  \end{array}
 \right) =
 \left[
  \begin{array}{ccc}
     D_{11} & D_{12} & D_{16} \\
     D_{21} & D_{22} & D_{26} \\
     D_{61} & D_{62} & D_{66}
  \end{array}
 \right]
 \left(
  \begin{array}{c}
     \kappa_{x} \\
     0 \\
     0 
  \end{array}
 \right)
```

```math
 m_x = D_{11} \kappa_x
```

```math
 E_{x,b} = \frac{12}{t_{ges}^3}D_{11}
```

Somit ergeben sich alle Ingenieurskonstanten mit Querkontraktionsbehinderung zu:

```math
\begin{eqnarray}
 E_{x,b} & = & \frac{12}{t_{ges}^3}D_{11} \\
 E_{y,b} & = & \frac{12}{t_{ges}^3}D_{22} \\
 G_{x,b} & = & \frac{12}{t_{ges}^3}D_{66} \\
\end{eqnarray}
```

und ohne Querkontraktionsbehinderung zu:

```math
\begin{eqnarray}
 E_{x,b} & = & \frac{12}{(D^{-1})_{11} \cdot t_{ges}^3} \\
 E_{y,b} & = & \frac{12}{(D^{-1})_{22} \cdot t_{ges}^3} \\
 G_{x,b} & = & \frac{12}{(D^{-1})_{66} \cdot t_{ges}^3} \\
\end{eqnarray}
```

Auch an dieser Stelle sind Querkontraktionszahlen wenig sinnvoll, da diese eher Querkrümmzahlen entsprechen.

Dieses Vorgehen gilt generell nur für symmetrische Laminate. Im Falle unsymmetrischer Laminate muss die Inverse der gesamten $`\mathbf{ABD}`$-Matrix gebildet und dann die entsprechenden Terme verwendet werden.

<a id="1">[1]</a> *J.N. Reddy*.
**Mechanics of Laminated Composite Plates and Shells- Theory and Analysis**.
CRC Press, Boca Raton, 2. auflage edition, 2003.

<a id="2">[2]</a> *H. Schürmann*.
**Konstruieren mit Faser-Kunststoff-Verbunden**.
Springer, 2003.

<a id="3">[3]</a> *M. Barth*.
**Umsetzung eines Moduls zur Betrachtung von Temperatur und Feuchtigkeit in Faser-Kunststoff-Verbunden für das Programm eLamX**.
ILR –LFT G 08-27, Technische Universität Dresden, April 2009.
