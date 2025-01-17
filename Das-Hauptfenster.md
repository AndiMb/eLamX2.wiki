## Aufbau

[[/images/main_window.png|Das Hauptfenster]]

### 1 - Dateiverwaltung

Die Dateiverwaltung bietet die Möglichkeit, ein neues Projekt zu erstellen, ein bestehendes Projekt zu öffnen und ein erstelltes Projekt zu speichern. Die Projekte werden als Dateien mit der Endung „.elamx“ an einem beliebigen Ort auf dem Rechner des Benutzers gespeichert. In der Datei werden nur alle Eingabevariablen, aber keine Ergebnisse gespeichert. Die Ergebnisse können separat exportiert werden. Die eLamX²-Dateien sind XML-Dateien, die bei Bedarf mit einem beliebigen Text- oder XML-Editor bearbeitet werden können. Es ist nicht notwendig, das Projekt zu speichern, um die Berechnungen durchzuführen.

[[/images/filenew24.png]] - Neues Projekt

[[/images/fileopen24.png]] - Projekt öffnen

[[/images/save24.png]] - Projekt speichern

### 2 - Export

Mit diesen Funktionen ist es möglich, die mit eLamX² erstellten Daten oder Bilder zu exportieren. Alle Diagramme und 3D-Ansichten können als PNG-Datei gespeichert werden und die Zahlenwerte der Diagramme können als Textdatei ausgegeben werden. Auf diese Weise können die Daten für andere Programme oder Dokumente verwendet werden.

[[/images/snapshot24.png]] - Bildschirmfoto

[[/images/export24.png]] - Rohdatenexport

### 3 - Materialverwaltung

Mit dieser Schaltfläche können Sie neue Materialien erstellen. Diese Materialien werden dann für die Definition von Laminatschichten oder mikromechanischen Materialien benötigt.

[[/images/addfibre24.png]] - Fasermaterial hinzufügen

[[/images/addmatrix24.png]] - Matrixmaterial hinzufügen

[[/images/addmicromechanicmaterial24.png]] - Mikromechanisches Material hinzufügen (definiert über Matrix, Fasermaterial und Faservolumengehalt)

[[/images/addmaterial24.png]] - Material hinzufügen

### 4 - Laminatverwaltung

Mit dieser Schaltfläche können Sie neue Laminate erstellen oder löschen.

[[/images/addlaminate24.png]] - Laminat hinzufügen

[[/images/deletelaminate24.png]] - Laminat löschen

### 5 - Allgemeine Module

In der Menüleiste können die gewünschten Module für das erstellte Laminat ausgewählt werden. Diese werden durch Symbole dargestellt. Von links nach rechts sind dies

[[/images/puck24.png]] - Modul zur 3D-Darstellung von Versagenskriterien im Spannungsraum,

[[/images/micromechanics24.png]] - Modul für den Vergleich mikromechanischer Modelle,

[[/images/optimization24.png]] - Modul für die Optimierung.

Je nach Modultyp wird durch Drücken der entsprechenden Schaltfläche ein neuer Unterpunkt im Laminat hinzugefügt (z.B. Berechnung) oder ein neues Fenster geöffnet (z.B. Versagenskriterien).

### 6 - Module für Materialien

[[/images/carpetplot24.png]] - Modul zur Erstellung von Teppichplots (kann nur ausgewählt werden, wenn das Material ausgewählt ist)

### 7 - Module für Laminate

[[/images/kcalc24.png]] - Berechnungsmodul,

[[/images/LastPlyFailureAnalysis24.png]] - Modul zur Analyse des Versagens der letzten Lage,

[[/images/buckling24.png]] - Stabilitätsmodul,

[[/images/deformation24.png]] - Modul Verformung,

[[/images/vibration24.png]] - Modul Eigenfrequenzanalyse,

[[/images/cutout24.png]] - Modul zur Berechnung der Spannung um Löcher,

[[/images/pressurevessel24.png]] - Modul zur Berechnung von zylindrischen Druckbehältern

[[/images/springin24.png]] - Modul zur Berechnung der Einfederung von Winkeln,

[[/images/laminatversagenskoerper24.png]] - Modul zur Erstellung eines Versagenskörpers,

[[/images/polarchart24.png]] - Modul zur Erstellung eines Polardiagramms.

### 8 - Projektexplorer

Alle erstellten Materialien und Laminate werden in diesem Unterfenster aufgelistet.

### 9 - Eigenschaftensfenster

Wird ein Element, z.B. ein Werkstoff, im Projektexplorer oder in einem anderen Unterfenster ausgewählt, werden alle für dieses Element definierten Eingabevariablen in diesem Fenster angezeigt und können bearbeitet werden.

### 10 - Editorbereich

In diesem Bereich des Hauptfensters werden alle anderen Unterfenster angezeigt, wie z.B. der Laminateditor.

### 11 - Fortschrittsbalken

Der Fortschritt einiger komplexerer Berechnungen wird in diesem Bereich angezeigt.

## Allgemeine Anmerkungen

Die Eingabe eines negativen Wertes für den Elastizitätsmodul, Schubmodul oder die Querkontraktionszahl eines Materials führt zu einer Benutzerwarnung (siehe unten). Die Berechnungen werden trotzdem durchgeführt, können aber zu fragwürdigen oder physikalisch unplausiblen Ergebnissen führen. In diesem Fall wird der Benutzer daher dringend gebeten, sowohl die Eingaben als auch die Ergebnisse auf Plausibilität zu überprüfen.

[[/images/warning_negative_elastic_modulus.png|Warnung negativer E-Modul]]
