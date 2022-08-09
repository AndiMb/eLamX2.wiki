## Allgemein

Mit Hilfe des Stabilitätsmoduls von eLamX² ist es möglich aus vorgegebenen Laminaten ebene Platten zu modellieren und diese mittels der Methode des "linearized prebuckling" auf ihre Eigenwerte und Eigenformen des Beulens zu untersuchen ([^Redd2003], [^Raed2009], [^Hau2009]). Die Berechnungen liefern dabei, aufgrund der verwendeten Ansätze, lediglich für symmetrische Laminate korrekte Ergebnisse. Sie beruhen auf dem Prinzip der virtuellen Verrückungen unter Nutzung globaler Ansatzfunktionen mittels eines Ritzansatzes. Zusätzlich ist es möglich die Platte mit Versteifungselementen zu versehen. Basierend auf dem im Hauptmenü von eLamX² festgelegten Laminat wird bei Aufruf des Stabilitätsmoduls automatisch die ABD-Matrix des Verbundes berechnet. Innerhalb dieses Vorgangs wird geprüft, ob es sich bei dem übergebenen um ein symmetrisches Laminat handelt. Bei diesen ist die Koppelsteifigkeitsmatrix B mit Nullen besetzt. Ist dies nicht der Fall erfolgt eine Warnmeldung.

Aufgrund der vorausgesetzten Symmetrie des Laminats beruhen die Berechnungen im Stabilitätsmodul von eLamX² ausschließlich auf der Biegesteifigkeitsmatrix $\mathbf{D}$ des Verbunds.

## Aufbau

[[images/stabilitaet.png|Modul Stabilität]]

### 1 - Eingabegrößen

Die Eingabe der Modellgrößen erfolgt getrennt für die Platte aus dem definierten Laminat und den zusätzlich aufgebrachten Versteifungselementen.

[[images/stabilitaet_eingabe_allgemein.png|Eingabe allgemein]] [[images/stabilitaet_eingabe_versteifung.png|Eingabe Versteifung]]

Zunächst wird über die Angabe von Länge und Breite aus dem vorgegebenen Laminat eine ebene Rechteckplatte modelliert. Nachfolgend ist die Angabe der gewünschten Randbedingungen nötig. Standardmäßig ist die allseitig gelenkige Lagerung der Platte voreingestellt. Daneben können über die Betätigung der Dropdownauswahl weitere Randbedingungen ausgewählt werden, welche durch entsprechende Symbole verdeutlicht werden.

* SS - beidseitig gelenkige Lagerung
* CC - beidseitig feste Einspannung
* CF - einseitig feste Einspannung und einseitig freie Lagerung
* FF - beidseitig freie Lagerung
* SC - einseitig gelenkige Lagerung und einseitig feste Einspannung
* SF - einseitig gelenkige Lagerung und einseitig freie Lagerung

Prinzipiell ist jede Kombination von Randbedingungen mit dem Stabilitätsmodul von eLamX² berechenbar. Des Weiteren sind die Membranschnittlasten auf die Platte in Form von biaxialem Druck und Schub vorzugeben. Vereinbarungsgemäß sind positive Lasten im Stabilitätsmodul von eLamX² als Zug- und negative aufgebrachte Belastungen als Drucklasten definiert. Die Definition der kritischen Beullast erfolgt über das Vorzeichen des berechneten Eigenwerts. Die anzugebende Termanzahl bezieht sich auf den verwendeten Ritzansatz. Zur Gewährleistung einer ausreichenden Rechengenauigkeit sollte sie nicht zu gering gewählt werden, beeinflusst jedoch für höhere Werte maßgeblich die Rechenzeit. Über die eingestellte Termanzahl ist zusätzlich die Anzahl der berechneten Eigenwerte und -formen gekoppelt. Die Anzahl der verwendeten Terme sollte so gewählt werden, dass diese größer ist als der größere Wert des Seitenverhältnis Länge/Breite bzw. Breite/Länge.

Zur Gewährleistung geschlossen-analytischer Lösungen wird in vielen Berechnungsmethoden und der Literatur von orthotropem oder quasiorthotropem Materialverhalten ausgegangen. In diesen Methoden wird somit der Einfluss der Biege-Drill-Kopplung durch die Terme $D_{16}$ und $D_{26}$ der Biegesteifigkeitsmatrix $\mathbf{D}$ nicht beachtet. Um die Ergebnisse von eLamX² mit denen der einschlägigen Literatur vergleichbar zu machen, existiert über eine Checkbox die Option die genannten Anteile auch in eLamX² zu vernachlässigen. Dadurch ergibt sich auch die Möglichkeit einer Abschätzung des Einfluss der anisotropen Eigenschaften eines Laminats und eine Aussage über die Sinnhaftigkeit der Vernachlässigung der genannten Terme.

Zur Erhöhung der Beullasten der Platte kann diese mit Versteifungselementen versehen werden. Diese werden als eindimensionale isotrope Bernoulli-Balken modelliert, berücksichtigen demnach Biege- und Torsionssteifigkeit. Der abstützende Einfluss eventueller Stringerflansche wird nicht berücksichtigt. Die Schwerpunkte der Stringerquerschnitte befinden sich nach der verwendeten Modellvorstellung in der Mittel- beziehungsweise Symmetrieebene der Platte. Es wird davon ausgegangen, dass es nicht vor dem Stabilitätsversagen der Platte zum lokalen Beulen der Stringersegmente kommt.

### 2 - Button Berechnen

Die Betätigung des Buttons Berechnen liefert die Eigenwerte und Eigenformen des Modells.

Im Falle eines unsymmetrischen Laminataufbaus wird folgenden Warnmeldung angezeigt.

[[images/warnung_unsymmetrisch.PNG]]

Trotz der Warnmeldung kann auch bei unsymmetrischen Laminaten das Stabilitätsmodul von eLamX² aufgerufen werden. Die Kontrolle der Sinnhaftigkeit der Ergebnisse obliegt in diesem Fall dem Nutzer. Das grafische Nutzer Interface hat das nachfolgend dargestellte Aussehen.


### 3 - Ergebnisausgabe

Ergebnis der Berechnungen mit dem Stabilitätsmodul von eLamX² sind Eigenwerte und Eigenvektoren. Zunächst erfolgt die Ausgabe des kritischen Lastvektors des Beulens der betrachteten Platte. Die kritischen Beullasten ergeben sich als Produkt der aufgebrachten Lasten und dem kleinsten positiven Eigenwert des linearisierten Beulproblems.

Ist keiner der berechneten Beulwerte positiv, so bezeichnet der betragsmäßig kleinste Wert den kritischen Eigenwert. Dieses Verhalten tritt beispielsweise auf, wenn die Platte mit reinem axialen Zug belastet wird.

Neben der Angabe der kritischen Beullasten erfolgt die betragsmäßig sortierte Ausgabe aller berechneten Eigenwerte des Stabilitätsproblems. Über die dargestellte Combobox wird die grafische Ausgabe der zugehörigen Eigenform des Beulens gesteuert.

Zusätzlich ist die Angabe zur Skalierung der resultierenden Durchbiegung der Eigenformen in deren grafischer Ausgabe möglich. Standardmäßig beträgt dieser Wert eins. Dies entspricht der Normierung der Durchbiegung auf den maximal in der Platte auftretenden Wert.

### 4 - grafische Eigenformausgabe

Neben der zahlenmäßigen Ausgabe der Eigenwerte wird die resultierende Eigenform für den gewählten Eigenwert grafisch wiedergegeben.

Die Darstellung erfolgt dreidimensional entsprechend des dargestellten kartesischen Koordinatensystems. Hierbei bezeichnen x und y die Achsen der Plattenebene. Die z-Achse zeigt in Dickenrichtung des Laminats. Die Versteifungselemente werden grau angezeigt, da davon ausgegangen wird, dass es vor dem Stabilitätsversagen der Platte nicht zum Beulen der Stringersegmente kommt. Die Versteifungen sind in der grafischen Ausgabe so positioniert, wie es der Modellvorstellung entspricht. Ihr Schwerpunkt liegt in der Plattenmittelebene. Das Modell kann mit Hilfe der gedrückten Maustasten in jede Position verschoben, gedreht und gezoomt werden.

[[images/maus_links.png]] - Drehen

[[images/maus_mitte.png]] - Zoomen

[[images/maus_rechts.png]] - Verschieben

### 5 - Ansichtsoptionen

Über diese Buttons kann die Ansicht der Eigenformen des Beulens der Rechteckplatte bearbeitet werden. So ist es mittels der oberen drei Buttons möglich die drei Ebenen des dreidimensionalen kartesischen Koordinatensystems anzuzeigen. Zusätzlich sind eine isometrische Darstellung und eine Anpassung der Darstellung der Beulformen an die vorhandene Fenstergröße möglich.

[[images/x-y.png]] - Blick auf die x-y-Ebene

[[images/x-z.png]] - Blick auf die x-z-Ebene

[[images/y-z.png]] - Blick auf die y-z-Ebene

[[images/diag.png]] - Isometrische Darstellung

[[images/fit.png]] - Anpassung an Fenstergröße

[[images/force.png]] - Anzeigen der wirkenden Kräfte

[[images/legend24.png]] - Einblenden der Legende bzw. Informationsbox

## Definition von Versteifungselementen

[[images/versteifungsassistent1.PNG|Versteifungsassistent1]]

Zur Definition von Versteifungselementen wird der Versteifungsassistent verwendet. Zunächst muss ausgewählt werden, was für einen Querschnitt die Versteifung haben soll. Hierfür stehen folgende Querschnitte zur Verfügung:

!FreieEingabeVersteifung.png! - Freier Versteifungsquerschnitt durch die Definition von des Elastizitätsmoduls E, des Flächenträgheitsmoments zweiter Ordnung I, Schubmoduls G und Torsionsflächenmoment J

[[images/IVersteifung.png]] - I-Querschnitt definiert durch Höhe, Breite, Elastizitätsmoduls E und Schubmoduls G

[[images/TVersteifung.png]] - T-Querschnitt definiert durch Fußhöhe, Fußbreite, Steghöhe, Stegbreite, Elastizitätsmoduls E und Schubmoduls G

Die weitere Modellierung der Versteifungselemente ist abhängig von jeweiligen Typ. 

[[images/versteifungsassistent2.PNG|Versteifungsassistent2]]

[[images/versteifungsassistent3.PNG|Versteifungsassistent3]]

Generell muss die Richtung der Versteifung angegeben werden. Die Orientierung gibt dabei an, zu welcher Achse der Platte das Versteifungselement parallel verlaufen soll. Neben den mechanischen bzw. geometrischen Kennwerten der Versteifungselemente ist zusätzlich deren Position anzugeben. Diese Größe ist absolut und somit nicht mit der Größe der Platte gekoppelt. Sie beziehen sich auf das, in der 3D-Ansicht dargestellte Koordinatensystem. Werden die Abmessungen der Platte geändert, so bleibt die Position der Versteifungselemente konstant. Es sind nur Anordnungen von Versteifungselementen innerhalb der Plattengeometrie sinnvoll. Werden dennoch Stringer außerhalb der Plattengrenzen definiert, so werden diese zwar zunächst in der Tabelle der Versteifungselemente und in der 3D-Ansicht angezeigt, während der Berechnung aber nicht berücksichtigt.

Eine nachträgliche Änderung der Position, Richtung oder der eingegebenen Daten ist innerhalb der Tabellendarstellung oder des Eigenschaftsfensters im Hauptfenster möglich. Über einen Rechtsklick auf die Versteifung kann diese bearbeitet, kopiert oder  gelöscht werden.

Soll eine Versteifung ohne Torsionssteifigkeit modelliert werden, erfolgt dies, indem G, J oder beide zu Null gesetzt werden. Jedes Versteifungselement kann unterschiedliche Material- und Geometriekennwerte besitzen.

[^Redd2003]: J.N. Reddy.
Mechanics of Laminated Composite Plates and Shells- Theory and Analysis.
CRC Press, Boca Raton, 2. auflage edition, 2003.

[^Raed2009]: M. Rädel.
Erweiterung des Moduls zur Stabilitätsbetrachtung von Faser-Kunststoff-Verbunden des Programms eLamX.
ILR –LFT G 09-10, Technische Universität Dresden, Juni 2009.

[^Hau2009]: A. Hauffe.
Neue Methode zur schnellen Beulberechnung von geschichteten Platten.
ILR-LFT 09-13IR, Technische Universität Dresden, July 2009.