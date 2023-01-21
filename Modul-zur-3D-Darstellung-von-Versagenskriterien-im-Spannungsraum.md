h1. Modul zur 3D-Darstellung von Versagenskriterien im Spannungsraum

h2. Allgemein

In diesem Modul lassen sich die Versagenskörper für verschiedenste Versagenskriterien und Festigkeiten darstellen. Es können mehrere Versagenskörper gleichzeitig dargestellt werden !cite{Kapp2009}.

Bei den zurzeit implementierten Festigkeitskriterien handelt es sich um:

* Puck-Kriterium !cite{Schu2004} (basiert auf !cite{Puck1995} mit Vereinfachung bezüglich Faserbruch und einem Abschwächungsfaktor bei Interaktion von Spannungen in Faserrichtung und außerhalb der Faserrichtung)
* ZTL-Kriterium !cite{Roth1975}, !cite{Kroe1982},
* Hashin-Kriterium !cite{Hash1980},
* FMC (Cuntze-Kriterium) !cite{Cuntze2006}, ehemals !cite{Cuntze2004},
* Tsai-Wu-Pauschalkriterium !cite{Tsai1971},
* maximales Spannungskriterium,
* Sun-Kriterium !cite{Sun1998},
* Rotem-Kriterium !cite{Rotem1998},
* Edge-Kriterium !cite{Edge1998},
* Mayes-Kriterium !cite{Mayes2004}.

h2. Aufbau

p=. {{thumbnail(versagensansicht3d.png,size=500, title=Versagensansicht 3D)}}

h3. 1 - Kriterienauswahl

Für die Festigkeit von Faserverbundschichten unter multiaxialer Belastung gibt es verschiedenste Versagenskriterien. Diese beruhen zumeist auf empirischen oder semi-empirischen Modellen, welche auf der Auswertung uniaxialer Zug- und Druckversuchen basieren. Dabei wird die Verbundschicht als homogene Schicht angesehen. In diesem Fenster erfolgt die Auswahl der darzustellenden Kriterien in Form von den aus ihnen resultierenden Versagenskörpern.

h3. 2 - Parameter

Zusätzlich lassen sich die Festigkeiten der Verbundschicht, sowie zusätzliche Parameter, welche zur Berechnung benötigt werden, festgelegen. Standardmäßig sind für die zusätzlichen Parameter sinnvolle Werte eingetragen. Diese können jedoch jederzeit durch eigene Werte ersetzt werden.

Neben den eigentlichen Festigkeiten gibt es für einige Versagenskriterien zusätzliche Parameter. Diese können unter "Zusätzliche Eigenschaften" eingegeben werden.

h3. 3 - Grafische Ausgabe der Versagenskörper

In diesem Fenster erfolgt eine dreidimensionale Darstellung der resultierenden Versagenskörper der verschiedenen Kriterien. Diese können mit Hilfe der gedrückten Maustasten in jede Position verschoben, gedreht und gezoomt werden.

!maus_links.png! - Drehen

!maus_mitte.png! - Zoomen

!maus_rechts.png! - Verschieben

h3. 4 - Ansichtsoptionen

Über diese Buttons kann die Ansicht der Versagenskörper bearbeitet werden. So ist es mittels der oberen drei Buttons möglich die drei Ebenen des dreidimensionalen Spannungsraums anzuzeigen. Zusätzlich sind eine isometrische Darstellung und eine Anpassung der Versagenskörper an die vorhandene Fenstergröße möglich. Als zusätzliche Option lassen sich die Versagenskörper mit oder ohne Vernetzung darstellen.

!x-y.png! - Blick auf die x-y-Ebene
!x-z.png! - Blick auf die x-z-Ebene
!y-z.png! - Blick auf die y-z-Ebene
!diag.png! - Isometrische Darstellung
!fit.png! - Anpassung an Fenstergröße
!net.png! - Darstellung des Netzes ein- und ausschalten

!putbib{}