# Backend

Da es im Github Wiki nicht möglich ist lokale Bilder zu verlinken, gibt es hier nur ein Klassendiagramm in sehr kurz und in Textform. Das richtige Klassendiagramm ist auf userer Dropbox.

## Model

Im Model gibt es 2 Klassen:

Der Controller ist für das Login zuständig also login, logout und registrieren.
Der User ist das andere. Es sind viele Körper-Informationen von Nöten um den BMI und andere Dinge zu berechen und so das optimale Training zu finden.

## View

In der View gibt es auch zwei Klassen, die erste ist für das allgemeine Handling des Windows zuständig.
Die andere für den Userspezifischen Teil. Unter anderem also die Settings oder der KalorienverbrauchForm.

## Control

Im Control, dem Backend, werden alle Berechnungen gemacht. In diesen drei Klassen werden zum Beispiel der BMI berechnet oder der Kalorienverbrauch. Dazu gibt es je eine Klasse und den Controller über den man diese aufrufen kann.


**Dazu gibt es in unserer Dropbox ein Klassendiagramm:
Dokumente/Architektur/Grobe_Klassenarchitektur.png**