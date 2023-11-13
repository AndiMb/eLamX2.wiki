## Allgemein

In diesem Modul lassen sich die Versagenskörper für verschiedenste Versagenskriterien und Festigkeiten darstellen. Es können mehrere Versagenskörper gleichzeitig dargestellt werden !cite{Kapp2009}.

Bei den zurzeit implementierten Festigkeitskriterien handelt es sich um:

* Puck-Kriterium !cite{Schu2004} (basiert auf !cite{Puck1995} mit Vereinfachung bezüglich Faserbruch und einem Abschwächungsfaktor bei Interaktion von Spannungen in Faserrichtung und außerhalb der Faserrichtung)
* ZTL-Kriterium !cite{Roth1975}, !cite{Kroe1982},
* Hashin-Kriterium !cite{Hash1980},
* FMC (Cuntze-Kriterium) [^Cuntze2006], ehemals [^Cuntze2004],
* Tsai-Wu-Pauschalkriterium !cite{Tsai1971},
* maximales Spannungskriterium,
* Sun-Kriterium !cite{Sun1998},
* Rotem-Kriterium !cite{Rotem1998},
* Edge-Kriterium !cite{Edge1998},
* Mayes-Kriterium !cite{Mayes2004}.

Hinweis zum FMC-Kriterium:
Aus der Quelle !cite{Cuntze2006} wird Gleichung 10b statt der in der Quelle bevorzugten Gleichung 11a verwendet. Beide Gleichungen sind nur für eines Reservefaktor von 1, also für die eigentliche Versagensbedingung identisch. Bei der Verwendung von Gleichung 11a lässt sich bei einer Multiplikation aller Spannungsanteile mit einem Reservefaktor, dieser nicht mehr ausklammern. Dies führt dazu, dass bei Verwendung von Gleichung 11a es nicht mehr möglich ist, im Falle eines Reservefaktors von 0,1 alle Lasten mit einem Faktor 10 zu versehen und damit einen Reservefaktor von 1 zu erreichen. Das Verhalten des Versagenskriteriums wird durch die Verwendung von Gleichung 11a nicht-linear. Es wird angenommen, dass eLamX²-Nutzende ein solches Verhalten nicht erwarten, was zu größeren Fehlern führen könnte.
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

[1] I. Kappes.
Implementierung von Festigkeitsmodellen für Faser-Kunststoff-Verbunde in eLamX.
ILR –LFT G 08-40, Technische Universität Dresden, April 2009.

[2] H. Schürmann.
Konstruieren mit Faser-Kunststoff-Verbunden.
Springer, 2004.

[3] A. Puck and H. Schürmann.
Failure analysis of frp laminates by means of physically based phenomenological models.
Composite Science and Technology, 58(7):1045-1067, 1998.

[4] S. Roth and J. Windhövel.
Zukunftstechnik- Luftfahrt ZTL, Fasertechnik, Teil B: Mechanische Eigenschaften von Faserverbunden.
Technical report, Dornier GmbH Friedrichshafen, 1975.

[5] Kröber.
Bruchhypothese und Reservefaktoren für unidirektionale Einzelschichten in Faserverbunden, 1982.
HSB 51301-01, Ausgabe A, Jahr 82.

[6] Z. Hashin.
Failure criteria for unidirectional fiber composites.
Journal of Applied Mechanics, 47:329-334, 1980.

[^Cuntze2006] R.G. Cuntze.
Efficient 3d and 2d failure conditions for ud laminae and their application within the verification of the laminate design.
Composites Science and Technology, 66:1081-1096, 2006.

[^Cuntze2004] R.G. Cuntze and A. Freund.
The predictive capability of failure mode concept-based strength criteria for multidirectional laminates.
Composites Science and Technology, 64:343-377, 2004.

[9] S.W. Tsai and E.M. Wu.
A general theory of strength for anisotropic materials.
Journal of Composite Materials, Vol. 5:58-80, 1970.

[10] C.T. Sun and J. Tao.
Prediction of failure envelopes and stress /strain behaviour of composite laminates.
Composites Science and Technology, 58(7):1125-1136, 1998.

[11] A. Rotem.
Prediction of laminate failure with the rotem failure criterion.
Composites Science and Technology, 58(7):1083-1094, 1998.

[12] E.C. Edge.
Stress-based grant-sanders method for predicting failure of composite laminates.
Composites Science and Technology, 58(7):1033-1041, 1998.

[13] J.S. Mayes and A.C. Hansen.
Composite laminate failure analysis using multicontinuum theory.
Composites Science and Technology, 64(3-4):379-394, 2004.