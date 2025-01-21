## Allgemein

In diesem Modul lassen sich die Versagenskörper für verschiedenste Versagenskriterien und Festigkeiten darstellen. Es können mehrere Versagenskörper gleichzeitig dargestellt werden [[1]](#1).

Bei den zurzeit implementierten Festigkeitskriterien handelt es sich um:

* Puck-Kriterium [[2]](#2) (basiert auf [[3]](#3) mit Vereinfachung bezüglich Faserbruch und einem Abschwächungsfaktor bei Interaktion von Spannungen in Faserrichtung und außerhalb der Faserrichtung)
* ZTL-Kriterium [[4]](#4), [[5]](#5),
* Hashin-Kriterium [[6]](#6),
* FMC (Cuntze-Kriterium) [[7]](#7), ehemals [[8]](#8),
* Tsai-Wu-Pauschalkriterium [[9]](#9),
* maximales Spannungskriterium,
* Sun-Kriterium [[10]](#10),
* Rotem-Kriterium [[11]](#11),
* Edge-Kriterium [[12]](#12),
* Mayes-Kriterium [[13]](#13).

Hinweis zum [[FMC|Failure Mode Concept (FMC) Kriterium]]-Kriterium:
Aus der Quelle [[7]](#7) wird Gleichung 10b statt der in der Quelle bevorzugten Gleichung 11a verwendet. Beide Gleichungen sind nur für einen Reservefaktor von 1, also für die eigentliche Bruchbedingung identisch. Bei der Verwendung von Gleichung 11a lässt sich bei einer Multiplikation aller Spannungsanteile mit einem Reservefaktor, dieser nicht mehr ausklammern. Dies führt dazu, dass es bei Verwendung von Gleichung 11a nicht mehr möglich ist, im Falle eines Reservefaktors von 0,1 alle Lasten mit einem Faktor 10 zu multiplizieren und damit einen Reservefaktor von 1 zu erreichen. Das Verhalten des Versagenskriteriums wird durch die Verwendung von Gleichung 11a nicht-linear. Es wird angenommen, dass eLamX²-Nutzende ein solches Verhalten nicht erwarten, was zu größeren Fehlern führen könnte.
Zudem wird eine Prüfung eingeführt, dass der Zähler grundsätzlich positiv bleiben muss, um mathematisch unzulässige Operationen während der Potenzbildung mit m zu vermeiden.

## Aufbau

[[images/versagensansicht3d.png|Versagensansicht 3D]]

### 1 - Kriterienauswahl

Für die Festigkeit von Faserverbundschichten unter multiaxialer Belastung gibt es verschiedenste Versagenskriterien. Diese beruhen zumeist auf empirischen oder semi-empirischen Modellen, welche auf der Auswertung uniaxialer Zug- und Druckversuchen basieren. Dabei wird die Verbundschicht als homogene Schicht angesehen. In diesem Fenster erfolgt die Auswahl der darzustellenden Kriterien in Form von den aus ihnen resultierenden Versagenskörpern.

### 2 - Parameter

Zusätzlich lassen sich die Festigkeiten der Verbundschicht, sowie zusätzliche Parameter, welche zur Berechnung benötigt werden, festgelegen. Standardmäßig sind für die zusätzlichen Parameter sinnvolle Werte eingetragen. Diese können jedoch jederzeit durch eigene Werte ersetzt werden.

Neben den eigentlichen Festigkeiten gibt es für einige Versagenskriterien zusätzliche Parameter. Diese können unter "Zusätzliche Eigenschaften" eingegeben werden.

### 3 - Grafische Ausgabe der Versagenskörper

In diesem Fenster erfolgt eine dreidimensionale Darstellung der resultierenden Versagenskörper der verschiedenen Kriterien. Diese können mit Hilfe der gedrückten Maustasten in jede Position verschoben, gedreht und gezoomt werden.

[[images/maus_links.png]] - Drehen

[[images/maus_mitte.png]] - Zoomen

[[images/maus_rechts.png]] - Verschieben

### 4 - Ansichtsoptionen

Über diese Buttons kann die Ansicht der Versagenskörper bearbeitet werden. So ist es mittels der oberen drei Buttons möglich die drei Ebenen des dreidimensionalen Spannungsraums anzuzeigen. Zusätzlich sind eine isometrische Darstellung und eine Anpassung der Versagenskörper an die vorhandene Fenstergröße möglich. Als zusätzliche Option lassen sich die Versagenskörper mit oder ohne Vernetzung darstellen.

[[images/x-y.png]] - Blick auf die x-y-Ebene

[[images/x-z.png]] - Blick auf die x-z-Ebene

[[images/y-z.png]] - Blick auf die y-z-Ebene

[[images/diag.png]] - Isometrische Darstellung

[[images/fit.png]] - Anpassung an Fenstergröße

[[images/net.png]] - Darstellung des Netzes ein- und ausschalten

<a id="1">[1]</a> *I. Kappes*.
**Implementierung von Festigkeitsmodellen für Faser-Kunststoff-Verbunde in eLamX**.
ILR –LFT G 08-40, Technische Universität Dresden, April 2009.

<a id="2">[2]</a> *H. Schürmann*.
**Konstruieren mit Faser-Kunststoff-Verbunden**.
Springer, 2004. [![DOI:10.1007/978-3-540-72190-1](https://zenodo.org/badge/DOI/10.1007/978-3-540-72190-1.svg)](https://doi.org/10.1007/978-3-540-72190-1)

<a id="3">[3]</a> *A. Puck and H. Schürmann*.
**Failure analysis of frp laminates by means of physically based phenomenological models**.
Composite Science and Technology, 58(7):1045-1067, 1998. [![DOI:10.1016/S0266-3538(96)00140-6](https://zenodo.org/badge/DOI/10.1016/S0266-3538(96)00140-6.svg)](https://doi.org/10.1016/S0266-3538(96)00140-6)

<a id="4">[4]</a> *S. Roth and J. Windhövel*.
**Zukunftstechnik- Luftfahrt ZTL, Fasertechnik, Teil B: Mechanische Eigenschaften von Faserverbunden**.
Technical report, Dornier GmbH Friedrichshafen, 1975.

<a id="5">[5]</a> *Kröber*.
**Bruchhypothese und Reservefaktoren für unidirektionale Einzelschichten in Faserverbunden**, 1982.
HSB 51301-01, Ausgabe A, Jahr 82.

<a id="6">[6]</a> *Z. Hashin*.
**Failure criteria for unidirectional fiber composites**.
Journal of Applied Mechanics, 47:329-334, 1980. [![DOI:10.1115/1.3153664](https://zenodo.org/badge/DOI/10.1115/1.3153664.svg)](https://doi.org/10.1115/1.3153664)

<a id="7">[7]</a> *R.G. Cuntze*.
**Efficient 3d and 2d failure conditions for ud laminae and their application within the verification of the laminate design**.
Composites Science and Technology, 66:1081-1096, 2006. [![DOI:10.1016/j.compscitech.2004.12.046](https://zenodo.org/badge/DOI/10.1016/j.compscitech.2004.12.046.svg)](https://doi.org/10.1016/j.compscitech.2004.12.046)

<a id="8">[8]</a> *R.G. Cuntze and A. Freund*.
**The predictive capability of failure mode concept-based strength criteria for multidirectional laminates**.
Composites Science and Technology, 64:343-377, 2004. [![DOI:10.1016/S0266-3538(03)00218-5](https://zenodo.org/badge/DOI/10.1016/S0266-3538(03)00218-5.svg)](https://doi.org/10.1016/S0266-3538(03)00218-5)

<a id="9">[9]</a> *S.W. Tsai and E.M. Wu*.
**A general theory of strength for anisotropic materials**.
Journal of Composite Materials, Vol. 5:58-80, 1970. [![DOI:10.1177/002199837100500106](https://zenodo.org/badge/DOI/10.1177/002199837100500106.svg)](https://doi.org/10.1177/002199837100500106)

<a id="10">[10]</a> *C.T. Sun and J. Tao*.
**Prediction of failure envelopes and stress /strain behaviour of composite laminates**.
Composites Science and Technology, 58(7):1125-1136, 1998. [![DOI:10.1016/S0266-3538(97)00013-4](https://zenodo.org/badge/DOI/10.1016/S0266-3538(97)00013-4.svg)](https://doi.org/10.1016/S0266-3538(97)00013-4)

<a id="11">[11]</a> *A. Rotem*.
**Prediction of laminate failure with the rotem failure criterion**.
Composites Science and Technology, 58(7):1083-1094, 1998. [![DOI:10.1016/B978-008044475-8/50012-3](https://zenodo.org/badge/DOI/10.1016/B978-008044475-8/50012-3.svg)](https://doi.org/10.1016/B978-008044475-8/50012-3)

<a id="12">[12]</a> *E.C. Edge*.
**Stress-based grant-sanders method for predicting failure of composite laminates**.
Composites Science and Technology, 58(7):1033-1041, 1998. [![DOI:10.1016/S0266-3538(96)00139-X](https://zenodo.org/badge/DOI/10.1016/S0266-3538(96)00139-X.svg)](https://doi.org/10.1016/S0266-3538(96)00139-X)

<a id="13">[13]</a> *J.S. Mayes and A.C. Hansen*.
**Composite laminate failure analysis using multicontinuum theory**.
Composites Science and Technology, 64(3-4):379-394, 2004. [![DOI:10.1016/B978-008044475-8/50019-6](https://zenodo.org/badge/DOI/10.1016/B978-008044475-8/50019-6.svg)](https://doi.org/10.1016/B978-008044475-8/50019-6)
