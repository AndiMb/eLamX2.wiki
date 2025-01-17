eLamX² ermöglicht die Berechnung von Eigenwerten und Eigenmoden des Beulens für ebene Platten aus gegebenen Laminaten mit Hilfe der „linearisierten Vorbeulmethode“ ([[1]](#1), [[2]](#2), [[3]](#3)).

Die in eLamX² implementierte Theorie wird im folgenden Artikel beschrieben.

## Allgemeine Anmerkung

In eLamX² liegt der Ursprung des Koordinatensystems in der Mitte der Platte. Daher sind die Koordinatenbereiche

```math
\begin{array}{c}
-\frac{L}{2} \leq x \leq \frac{L}{2} \ , \\
-\frac{W}{2} \leq y \leq \frac{W}{2} \ ,
\end{array}
```

wobei $`L`$ die Länge und $`W`$ die Breite der Platte ist.

Zur Vereinfachung wird im Folgenden stattdessen ein Koordinatensystem verwendet, dessen Ursprung in der linken unteren Ecke der Platte liegt:

```math
\begin{array}{c}
0 \leq x \leq a \ , \\
0 \leq y \leq b \ .
\end{array}
```

## Grundlagen

Grundlage ist die schwache Form nach dem Prinzip der minimalen virtuellen Energie einer rechteckigen Verbundplatte mit symmetrischem Aufbau [[1]](#1). Für die Stabilitätsanalyse wird die Grundgleichung durch das Eigenwertproblem gebildet

```math
\left(\mathbf{K} - \lambda\mathbf{K}^{G}\right) \mathbf{c} = \mathbf{0} \ ,
```

wobei $`\mathbf{K} \in \mathbb{R}^{m \cdot n \times m \cdot n}`$ die elastische und $`\mathbf{K}^{G} \in \mathbb{R}^{m \cdot n \times m \cdot n}`$ die geometrische Steifigkeitsmatrix, den Eigenwert $`\lambda`$ und den Eigenvektor $`\mathbf{c}`$.

Die Einträge der elastischen Steifigkeitsmatrix sind definiert als

```math
\begin{array}{c}
\mathbf{K}_{\left(ij\right)\left(kl\right)} = & \int_{0}^{a} \int_{0}^{b} \left\lbrace k_{11} + k_{12} + k_{22} + k_{66} + k_{16} + k_{26} \right\rbrace \mathbf{d}y \mathbf{d} x \\
& + \int_{0}^{a} \left( E I_{yy} \frac{\mathrm{d}^2 X_{i}}{\mathrm{d} x^2}  Y_{j} \frac{\mathrm{d}^2 X_{k}}{\mathrm{d} x^2} Y_{l} + G I_{t} \frac{\mathrm{d} X_{i}}{\mathrm{d} x} \frac{\mathrm{d} Y_{j}}{\mathrm{d} y} \frac{\mathrm{d} X_{k}}{\mathrm{d} x} \frac{\mathrm{d} Y_{l}}{\mathrm{d} y} \right) \mathbf{d} x
\end{array} \ ,
```

mit

```math
k_{11} = D_{11} \frac{\mathrm{d}^2 X_{i}}{\mathrm{d} x^2} Y_{j} \frac{\mathrm{d}^2 X_{k}}{\mathrm{d} x^2} Y_{l} \ ,
```

```math
k_{12} = D_{12} \left(X_{i} \frac{\mathrm{d}^2 Y_{j}}{\mathrm{d} y^2} \frac{\mathrm{d}^2 X_{k}}{\mathrm{d} x^2} Y_{l} + \frac{\mathrm{d}^2 X_{i}}{\mathrm{d} x^2} Y_{j} X_{k} \frac{\mathrm{d}^2 Y_{l}}{\mathrm{d} y^2} \right) \ ,
```

```math
k_{22} = D_{22} X_{i} \frac{\mathrm{d}^2 Y_{j}}{\mathrm{d} y^2} X_{k} \frac{\mathrm{d}^2 Y_{l}}{\mathrm{d} y^2} \ ,
```

```math
k_{66} = 4 D_{66} \frac{\mathbf{d} X_{i}}{\mathbf{d}x} \frac{\mathbf{d} Y_{j}}{\mathbf{d}y} \frac{\mathbf{d} X_{k}}{\mathbf{d}x} \frac{\mathbf{d} Y_{l}}{\mathbf{d}y} \ ,
```

```math
k_{16} = 2 D_{16} \left( \frac{\mathbf{d} X_{i}}{\mathbf{d}x} \frac{\mathbf{d} Y_{j}}{\mathbf{d}y} \frac{\mathbf{d}^2 X_{k}}{\mathbf{d}x^2}Y_{l} + \frac{\mathbf{d}^2 X_{i}}{\mathbf{d}x^2} Y_{j} \frac{\mathbf{d} X_{k}}{\mathbf{d}x} \frac{\mathbf{d} Y_{l}}{\mathbf{d}y} \right) \ ,
```

```math
k_{26} = 2 D_{26} \left( \frac{\mathbf{d} X_{i}}{\mathbf{d}x} \frac{\mathbf{d} Y_{j}}{\mathbf{d}y} X_{k} \frac{\mathbf{d}^2 Y_{l}}{\mathbf{d}y^2}Y_{l} +  X_{i} \frac{\mathbf{d}^2 Y_{j}}{\mathbf{d}y^2} \frac{\mathbf{d} X_{k}}{\mathbf{d}x} \frac{\mathbf{d} Y_{l}}{\mathbf{d}y} \right) \ ,
```

wobei $`X_{i} \left(x\right)`$ und $`Y_{j} \left(y\right)`$ beliebige, für das jeweilige Problem geeignete Funktionen sind. Diese ergeben sich aus dem Ritz-Verfahren zur Beschreibung der vertikalen Verschiebung $`w \left(x,y\right)`$, wobei $x$ und $y$ die Raumkoordinaten in der Ebene der Platte sind [[1]](#1)

```math
w\left(x,y\right) \approx w_{nm}\left(x,y\right) = \sum_{i=1}^{m} \sum_{j=1}^{n} c_{ij} \varphi_{ij} \left(x,y\right) \ ,
```

mit

```math
\varphi_{ij} \left(x,y\right) \coloneqq X_{i} \left(x\right) Y_{j}\left(y\right) \ .
```

Eine zusätzliche Versteifung wird durch die Balkeneigenschaften $`E`$ (E-Modul), $`G`$ (Schubmodul), $`I_{yy}`$ (Biegeträgheitsmoment) und $`I_{t}`$ (Torsionsträgheitsmoment) berücksichtigt.

Die geometrische Steifigkeitsmatrix wird wie folgt gebildet

```math
\ \mathbf{K}^{G}_{\left(ij\right)\left(kl\right)} = \int_{0}^{a} \int_{0}^{b} \left[ n_{x}^{0} \frac{\mathbf{d} X_{i}}{\mathbf{d}x} Y_{j} \frac{\mathbf{d} X_{k}}{\mathbf{d}x} Y_{l} + n_{xy}^{0} \left( X_{i} \frac{\mathbf{d} Y_{i}}{\mathbf{d}y} \frac{\mathbf{d} X_{k}}{\mathbf{d}x} Y_{l} + \frac{\mathbf{d} X_{i}}{\mathbf{d}x} Y_{j} X_{k} \frac{\mathbf{d} Y_{l}}{\mathbf{d}y} \right) + n_{y}^{0} X_{i} \frac{\mathbf{d} Y_{j}}{\mathbf{d}y} X_{k} \frac{\mathbf{d} Y_{l}}{\mathbf{d}y} \right] \mathbf{d}y \mathbf{d}x \ ,
```

mit der durch die Schnittkräfte $`n_{x}^{0}`$, $`n_{y}^{0}`$, $`n_{xy}^{0}`$ definierten Anfangsbelastung.

## Ansatzfunktionen

Zur Lösung des in Abschnitt [Grundlagen](#Grundlagen) beschriebenen Eigenwertproblems müssen je nach Randbedingungen geeignete Ansatzfunktionen gewählt werden. Grundlage sind die Ansatzfunktionen

```math
\begin{array}{rl}
X_{i} \left(x\right) &= c_{1x_{i}} \sin \left(\lambda_{i}x\right) +  c_{2x_{i}} \cos \left(\lambda_{i}x\right) +  c_{3x_{i}} \sinh \left(\lambda_{i}x\right) +  c_{4x_{i}} \cosh \left(\lambda_{i}x\right) +  c_{5x_{i}} \\
Y_{j} \left(y\right) &= c_{1y_{j}} \sin \left(\lambda_{j}y\right) +  c_{2y_{j}} \cos \left(\lambda_{j}y\right) +  c_{3y_{j}} \sinh \left(\lambda_{j}y\right) +  c_{4y_{j}} \cosh \left(\lambda_{j}y\right) +  c_{5y_{j}}
\end{array}
```

Je nach Randbedingungskombinationen sind die entsprechenden Randbedingungen, Koeffizienten und charakteristischen Gleichungen im Folgenden aufgeführt.

### SS (gelenkig - gelenkig)

#### Randbedingungen

```math
\begin{array}{c}
X_{i} \left(0,a\right) = 0 \\
\frac{\partial^2 X_{i}}{\partial x^2} \left(0,a\right) = 0
\end{array}
```

#### Koeffizienten

```math
\begin{array}{c}
c_{1_{i}} \neq 0 \\
c_{2_{i}} = c_{3_{i}} = c_{4_{i}} = c_{5_{i}} = 0
\end{array}
```

#### Charakteristische Gleichung

```math
\begin{array}{c}
\sin\left(\lambda_{i} a \right) = 0 \\
\lambda_{i} a = i \pi
\end{array}
```

### CC (eingespannt - eingespannt)

#### Randbedingungen

```math
\begin{array}{c}
X_{i} \left(0,a\right) = 0 \\
\frac{\partial X_{i}}{\partial x} \left(0,a\right) = 0
\end{array}
```

#### Koeffizienten

```math
\begin{array}{c}
c_{1_{i}} = -c_{3_{i}} = \frac{1}{\sin\left(\lambda_{i} a\right) - \sinh\left(\lambda_{i} a\right)} \\
c_{2_{i}} = -c_{4_{i}} = \frac{1}{\cosh\left(\lambda_{i} a\right) - \cos\left(\lambda_{i} a\right)} \\
c_{5_{i}} = 0
\end{array}
```

#### Charakteristische Gleichung

```math
\begin{array}{c}
\cos\left(\lambda_{i} a \right) \cosh\left(\lambda_{i} a\right) = 1 \\
\lambda_{i} a = 4.730, 7.853, 10.996, \ldots
\end{array}
```

### CF (eingespannt - frei)

#### Randbedingungen

```math
\begin{array}{c}
X_{i}\left(0\right) = \frac{\partial X_{i}}{\partial x} \left(0\right) = 0 \\
\frac{\partial^2 X_{i}}{\partial x^2} \left(a\right) = \frac{\partial^3 X_{i}}{\partial x^3} \left(a\right) = 0
\end{array}
```

#### Koeffizienten

```math
\begin{array}{c}
c_{1_{i}} = -c_{3_{i}} = \frac{1}{\sin\left(\lambda_{i} a\right) + \sinh\left(\lambda_{i} a\right)} \\
c_{2_{i}} = -c_{4_{i}} = \frac{1}{\cosh\left(\lambda_{i} a\right) + \cos\left(\lambda_{i} a\right)} \\
c_{5_{i}} = 0
\end{array}
```

#### Charakteristische Gleichung

```math
\begin{array}{c}
\cos\left(\lambda_{i} a \right) \cosh\left(\lambda_{i} a\right) = -1 \\
\lambda_{i} a = 1.875, 4.694, 7.855, \ldots
\end{array}
```

### FF (frei - frei)

#### Randbedingungen

```math
\begin{array}{c}
\frac{\partial^2 X_{i}}{\partial x^2} \left(0,a\right) = 0 \\
\frac{\partial^3 X_{i}}{\partial x^3} \left(0,a\right) = 0
\end{array}
```

#### Koeffizienten

```math
\begin{array}{c}
c_{1_{i}} = c_{3_{i}} = \frac{1}{\sin\left(\lambda_{i} a\right) - \sinh\left(\lambda_{i} a\right)} \\
c_{2_{i}} = c_{4_{i}} = \frac{1}{\cosh\left(\lambda_{i} a\right) + \cos\left(\lambda_{i} a\right)} \\
c_{5_{i}} = 1
\end{array}
```

#### Charakteristische Gleichung

```math
\begin{array}{c}
\cos\left(\lambda_{i} a \right) \cosh\left(\lambda_{i} a\right) = 1 \\
\lambda_{i} a = 4.730, 7.853, 10.966, \ldots
\end{array}
```

### SC (gelenkig - eingespannt)

#### Randbedingungen

```math
\begin{array}{c}
X_{i}\left(0\right) = \frac{\partial^2 X_{i}}{\partial x^2} \left(0\right) = 0 \\
X_{i}\left(a\right) = \frac{\partial X_{i}}{\partial x} \left(a\right) = 0
\end{array}
```

#### Koeffizienten

```math
\begin{array}{c}
c_{1_{i}} = \frac{1}{\sin\left(\lambda_{i} a\right)} \\
c_{3_{i}} = \frac{1}{\sinh\left(\lambda_{i} a\right)} \\
c_{2_{i}} = c_{4_{i}} = c_{5_{i}} = 0
\end{array}
```

#### Charakteristische Gleichung

```math
\begin{array}{c}
\tan\left(\lambda_{i} a \right) - \tanh\left(\lambda_{i} a\right) = 0 \\
\lambda_{i} a = 3.926, 7.068, 10.21, \ldots
\end{array}
```

### SF (gelenkig - frei)

#### Koeffizienten

```math
\begin{array}{c}
X_{i}\left(0\right) = \frac{\partial^2 X_{i}}{\partial x^2} \left(0\right) = 0 \\
\frac{\partial^2 X_{i}}{\partial x^2} \left(a\right) = \frac{\partial^3 X_{i}}{\partial x^3} \left(a\right) = 0
\end{array}
```

#### Koeffizienten

```math
\begin{array}{c}
c_{1_{i}} = \frac{1}{\sin\left(\lambda_{i} a\right)} \\
c_{3_{i}} = \frac{1}{\sinh\left(\lambda_{i} a\right)} \\
c_{2_{i}} = c_{4_{i}} = c_{5_{i}} = 0
\end{array}
```

#### Charakteristische Gleichung

```math
\begin{array}{c}
\tan\left(\lambda_{i} a \right) - \tanh\left(\lambda_{i} a\right) = 0 \\
\lambda_{i} a = 2.365, 3.926, 7.068, \ldots
\end{array}
```

## Lösen

Mit der [Grundformulierung](#grundlagen) und den [Ansatzfunktionen](#ansatzfunktionen) kann die Lösung durch Lösen des Eigenwertproblems erhalten werden

```math
\left(\mathbf{K} - \lambda\mathbf{K}^{G}\right) \mathbf{c} = \mathbf{0} \ .
```

Dadurch erhält man den Eigenwert $`\lambda`$ und den Eigenvektor $`\mathbf{c}`$. Dabei definiert $`\lambda`$ den Faktor zwischen der ursprünglichen Last und der kritischen Last:

```math
\left[ \begin{array}{c}
n_{x}^{crit} \\
n_{y}^{crit} \\
n_{xy}^{crit}
\end{array}\right] = 
\lambda \left[ \begin{array}{c}
n_{x}^{0} \\
n_{y}^{0} \\
n_{xy}^{0}
\end{array}\right] \ .
```

Die Genauigkeit der Lösung kann durch Einstellung der Anzahl der Pfadfunktionen in $`x`$- und $`y`$-Richtung $`m`$ bzw. $`n`$ eingestellt werden. Aufgrund der begrenzten Rechengenauigkeit sind bei bestimmten Randbedingungen numerische Instabilitäten aufgetreten. Aufgrund der hyperbolischen Funktion können sich Steifigkeitsmatrizen ergeben, die nur in den allerletzten Stellen unterschiedliche Werte haben. Da diese während des Lösungsprozesses subtrahiert werden, kann es zu künstlichen Nullen kommen. Daher ist in der vorliegenden Implementierung von eLamX² die maximale Anzahl von Ansatzfunktionen in $`x`$- und $`y`$-Richtung auf 20 begrenzt.

<a id="1">[1]</a> *J.N. Reddy*.
**Mechanics of Laminated Composite Plates and Shells- Theory and Analysis**.
CRC Press, Boca Raton, 2. auflage edition, 2003.

<a id="2">[2]</a> *M. Rädel*.
**Erweiterung des Moduls zur Stabilitätsbetrachtung von Faser-Kunststoff-Verbunden des Programms eLamX**.
ILR –LFT G 09-10, Technische Universität Dresden, Juni 2009.

<a id="3">[3]</a> *A. Hauffe*.
**Neue Methode zur schnellen Beulberechnung von geschichteten Platten**.
ILR-LFT 09-13IR, Technische Universität Dresden, July 2009.
