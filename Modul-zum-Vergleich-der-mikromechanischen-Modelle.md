h1. Modul zum Vergleich der mikromechanischen Modelle

h2. Allgemein

Mit diesem Modul können verschiedene in eLamX² implementierte mikromechanische Modelle miteinander verglichen werden !cite{Masl2010}. Die Darstellung erfolgt dabei über dem Faservolumengehalt des entstehenden Einzellagenmaterials. Dies dient der visuellen Darstellung der Modellunterschiede, sodass auch diskutiert werden kann, warum einige Modelle nur einen begrenzten Gültigkeitsbereich bezüglich des Faservolumengehalts besitzen, wie z.B. das Puck-Modell.

Zur Verwendung des Moduls ist die Definition von mindestens einem Fasermaterial und mindestens einem Matrixmaterial zwingend erforderlich.

Derzeit sind folgende mikromechanische Modell in eLamX² implementiert:

* Abolin'sh !cite{Abolin196513},
* Chamis !cite{chamis198421},
* HalpinTsai !cite{tsai198071}, !cite{mallick199379},
* Hopkins&Chamis !cite{gibson200778},
* Mischungsregel,
* Puck !cite{moser199223}.

h2. Aufbau

p=. {{thumbnail(mikromechanik.png,size=500, title=Modul Mikromechanik)}}

h3. 1 - Auswahl des Faser- und Matrixmaterials

Um die Modelle miteinander vergleichen zu können, muss ein Matrix- und ein Fasermaterial ausgewählt werden, die dann über verschiedene Faservolumengehalte miteinander verrechnet werden. 

Dies erfolgt durch die zwei Comboboxen.

h3. 2 - Zielgrößenauswahl

Die Darstellung erfolgt immer für eine Steifigkeitseigenschaften des Einzellagenmaterials. Hierfür stehen folgende Eigenschaften zur Auswahl:

* E-Modul in Faserrichtung $E_{\parallel}$,
* E-Modul quer zur Faserrichtung $E_{\perp}$,
* Querkontraktionszahl $\nu_{\parallel \perp}$,
* Schubmodul $G_{\parallel \perp}$.

h3. 3 - Auswahl der mikromechanischen Modell

In dieser Tabelle sind alle verfügbaren mikromechanischen Modell aufgelistet. Welche letztendlich dargestellt werden sollen, kann an dieser Stelle durch Auswahl mit der Checkbox erfolgen. Um die Modelle den Graphen schnell zuordnen zu können, befindet sich zum einen unter dem Graphen die Legende und zum anderen werden die Farben auch in der Tabelle dargestellt.

h3. 4 - Darstellung

In diesem Diagramm erfolgt die Darstellung der Zielgröße über dem Faservolumengehalt.

!putbib{}