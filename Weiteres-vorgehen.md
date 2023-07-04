Filterung der erhaltenen Daten.
Visualisierung in PowerBI.

16.06.

Problemstellung:

Die API erlaubt es nur maximal 15 Seiten a 100 Jobs in einem Call abzuholen.

Problemlösungsansatz:

Alle Postleitzahlen einzeln abfragen mit einem Radius von 0, um Dopplungen zu vermeiden.
Außerdem muss ein Exeptionhandling für NULL-Werte erstellt werden, da die API immer ganze Seiten zurückgibt.

Problemstellung:

Sortierung der Daten. PLZ und Orte haben eine N zu M Beziehung zueinander.

Problemlösungsansatz:

Es werden nur Postleitzahlen zum Filtern genutzt, da diese im Schnitt den Ort genauer Angeben, als der Ort selber.
Außerdem sind diese leichter zu Sortieren. -> eine Filterung auf den Ort kann im nachhinein geschehen. 


Grafiken:

Orte mit den meisten Jobs.
Meistgesuchte Jobs.
Arbeitgeber mit den meisten Angeboten.
EIntrittsdatum in 2 Wochen.
Veröffentlichung vor 2 Wochen