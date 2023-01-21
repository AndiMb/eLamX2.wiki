h1. Modul zur Berechnung der Spring-Ins von Winkeln

h2. Allgemein

Mit dem Spring-In-Modul kann die Winkeländerung beim Aushärten von Faserverbundbauteilen abgeschätzt werden.

Derzeit sind folgende Modelle in eLamX² implementiert:

* einfaches Radford-Modell (Gleichung (1) aus !cite{radford2000})
* erweitertes Radford-Modell (Gleichung (3) aus !cite{radford2000})

h2. Aufbau

p=. {{thumbnail(spring_in.png,size=500, title=Modul SpringIn)}}

h3. 1 - Eingabegrößen

In diesem Bereich werden die generellen Eingaben unabhängig vom Laminat vorgenommen.

Zunächst muss hier das Modell ausgewählt und die dazugehörigen Modellparameter angegeben werden. Zusätzlich müssen Größen wie der Ausgangswinkel, der Ausgangsradius, der Wärmeausdehnungskoeffizent in Dickenrichtung $\alpha_{T,dicke}$, die Basistemperatur bzw. Raumtemperatur $T_{Basis}$ und die Härtetemperatur $T_{Härtung}$ angegeben werden. Während der Berechnung wird angenommen, dass von der Härtetemperatur $T_{Härtung}$ auf die Basistemperatur $T_{Basis}$ abgekühlt wird.

Zuletzt muss angegeben werden, welche Richtung des Laminats die Umfangsrichtung des Radius ist. Dabei kann zwischen der 0°- und der 90°-Richtung gewählt werden. 

h3. 2 - Button Berechnen

Die Betätigung des Buttons Berechnen liefert die Winkeländerung und den neuen Winkel.

Im Falle eines unsymmetrischen Laminataufbaus wird folgende Warnmeldung angezeigt.

p=. !warnung_unsymmetrisch.png!

Trotz der Warnmeldung kann auch bei unsymmetrischen Laminaten das Spring-In-Modul von eLamX² aufgerufen werden. Die Kontrolle der Sinnhaftigkeit der Ergebnisse obliegt in diesem Fall dem Nutzer.

h3. 3 - Ergebnisausgabe

An dieser Stelle werden die Zahlenwerte der Winkeländerung und des neuen Winkles ausgegeben.

h3. 4 - grafische Ergebnisausgabe

In diesem Bereich wird die neue verformte Geometrie und die Ausgangsgeometrie dargestellt. Bei der Darstellung handelt es sich um die reale Verformung.

!putbib{}
