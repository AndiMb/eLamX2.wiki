Dieser Artikel beschreibt die Implementierung des von Cuntze [[1]](#1), [[2]](#2) entwickelten Failure Mode Concept (FMC) Kriteriums in eLamX².

## Eingabewerte

Als Eingabewerte müssen die folgenden Laminateigenschaften eingestellt werden:

* Längszugfestigkeit $`X_{t}`$,
* Längsdruckfestigkeit $`X_{c}`$,
* Querzugfestigkeit $`Y_{t}`$,
* Druckfestigkeit in Querrichtung $`Y_{c}`$,
* Scherfestigkeit $`SC`$,
* zusätzlicher FMC-Wert $`\mu_{\perp\parallel}`$,
* zusätzlicher FMC-Wert $`m`$.

## Versagenskriterium

Das Versagenskriterium wird für jede Laminatlage $i$ einzeln bewertet. Grundlage sind die Schichtspannungen in Längsrichtung $\sigma_{\parallel,i}$ und Querrichtung $\sigma_{\perp,i}$, sowie die Schubspannung $\tau_{i}$. Diese werden durch die [[Klassische Laminattheorie]] ermittelt.

```math
\vec{\sigma}_{loc,i} =
\left[\begin{array}{c}
\sigma_{\parallel,i} \\
\sigma_{\perp,i} \\
\tau_{i}
\end{array}\right]
```

an der Ober- und Unterseite des Laminats. Im Folgenden wird die Bewertung des Versagenskriteriums an der Ober- und Unterseite jeder Schicht vorgenommen.

Zunächst werden die Versagensfunktionen für Faserbruch berechnet

```math
F_{\parallel,i} =
\begin{cases}
    \left(\frac{\sigma_{\parallel,i}}{X_{t,i}}\right)^m & \text{if } \sigma_{\parallel,i} \geq 0 \\
    \left(\frac{-\sigma_{\parallel,i}}{X_{c,i}}\right)^m & \text{otherwise}
\end{cases}
```

und Zwischenfaserbruch

```math
F_{\perp,i} =
\begin{cases}
    \left(\frac{\sigma_{\perp,i}}{Y_{t,i}}\right)^m & \text{if } \sigma_{\perp,i} \geq 0 \\
    \left(\frac{-\sigma_{\perp,i}}{Y_{c,i}}\right)^m & \text{otherwise}
\end{cases} \ .
```

Im nächsten Schritt wird die Funktion für Matrixschubversagen angewendet. Dabei unterscheidet sich die Implementierung in eLamX² von [[1]](#1). Im Gegensatz zu [[1]](#1) wird Gleichung (10b) (siehe [[1]](#1), Seite 1087) anstelle von Gleichung (11a) (siehe [[1]](#1), Seite 1087) verwendet. Beide Gleichungen sind nur für einen Reservefaktor von 1 identisch, der die tatsächliche Versagensbedingung darstellt. Bei der Verwendung von Gleichung (11a) ist es nicht mehr möglich, den Reservefaktor bei der Multiplikation aller Spannungskomponenten mit einem Reservefaktor herauszurechnen. Beispielsweise ist es nicht möglich, bei einem Reservefaktor von 0,1 alle Belastungen mit dem Faktor 10 zu multiplizieren und damit einen Reservefaktor von 1 zu erreichen. Das Versagenskriterium wird also durch die Verwendung von Gleichung (11a) nichtlinear. Es wird davon ausgegangen, dass eLamX²-Benutzer kein nichtlineares Verhalten des Ausfallkriteriums erwarten, daher wird es durch Verwendung von Gleichung (10b) von [[1]](#1) linearisiert, wie unten angegeben. Neben dieser Modifikation wird eine Prüfung eingeführt, die einen positiven Zähler sicherstellt, um mathematisch unzulässige Operationen bei der Potenzierung mit $m$ zu vermeiden und damit ein robustes Verhalten von eLamX² zu gewährleisten.

```math
F_{\perp\parallel,i} =
\begin{cases}
    \left(\frac{\left\vert \tau_{i} \right\vert + \mu_{\perp\parallel}\cdot\sigma_{\perp,i}}{SC}\right)^m & \text{if } \left\vert \tau_{i} \right\vert \neq 0 \text{ and } \left(\left\vert \tau_{i} \right\vert + \mu_{\perp\parallel}\cdot\sigma_{\perp,i}\right) > 0 \\
    0 & \text{otherwise}
\end{cases} \ .
```

Dann wird der Versagensmodus für die Schicht $i$ wie folgt bestimmt:

* wenn $`F_{\parallel,i} > F_{\perp,i}`$ und $`F_{\parallel,i} > F_{\perp\parallel,i}`$ mit $`\sigma_{\parallel,i} \geq 0`$: _Faserbruch Zug_,
* wenn $`F_{\parallel,i} > F_{\perp,i}`$ und $`F_{\parallel,i} > F_{\perp\parallel,i}`$ mit $`\sigma_{\parallel,i} < 0`$: _Faserbruch Druck_,
* wenn $`F_{\parallel,i} > F_{\perp,i}`$ und $`F_{\parallel,i} \leq F_{\perp\parallel,i}`$: _Zwischenfaserbruch Schub_,
* wenn $`F_{\parallel,i} \leq F_{\perp,i}`$ und $`F_{\perp,i} > F_{\perp\parallel,i}`$ mit $`\sigma_{\perp,i} \geq 0`$: _Zwischenfaserbruch Zug_,
* wenn $`F_{\parallel,i} \leq F_{\perp,i}`$ und $`F_{\perp,i} > F_{\perp\parallel,i}`$ mit $`\sigma_{\perp,i} < 0`$: _Zwischenfaserbruch Druck_,
* wenn $`F_{\parallel,i} \leq F_{\perp,i}`$ und $`F_{\perp,i} \leq F_{\perp\parallel,i}`$: _Zwischenfaserbruch Schub_.

Der Gesamtreservefaktor für die Schicht $i$ wird schließlich wie folgt bestimmt:

```math
F_{i} = \frac{1}{\sqrt[m]{F_{\parallel,i} + F_{\perp,i} + F_{\perp\parallel,i}}} \ .
```

## Ausgabewerte

Als Ergebnisse werden sowohl der Ausfallmodus als auch der Gesamtreservefaktor für jede Schicht $i$ ausgegeben.


<a id="1">[1]</a> *R.G. Cuntze*.
**Efficient 3d and 2d failure conditions for ud laminae and their application within the verification of the laminate design**.
Composites Science and Technology, 66:1081-1096, 2006. [![DOI:10.1016/j.compscitech.2004.12.046](https://zenodo.org/badge/DOI/10.1016/j.compscitech.2004.12.046.svg)](https://doi.org/10.1016/j.compscitech.2004.12.046)

<a id="2">[2]</a> *R.G. Cuntze and A. Freund*.
**The predictive capability of failure mode concept-based strength criteria for multidirectional laminates**.
Composites Science and Technology, 64:343-377, 2004. [![DOI:10.1016/S0266-3538(03)00218-5](https://zenodo.org/badge/DOI/10.1016/S0266-3538(03)00218-5.svg)](https://doi.org/10.1016/S0266-3538(03)00218-5)
