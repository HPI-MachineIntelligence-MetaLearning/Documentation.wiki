**1. Update**

* Triple Loss:
    * Läuft aber trainiert nicht weil irgendwann "NaN" (Batch Normalization Layer (Mean)?)
    * pretrained Model laden funktioniert nicht weil wir die Architektur ändern
    * kurze Erklärung
* Google Paper die auch Triple Loss auf SSD
* Training lief durch auf balazierten Trainingsset (100 Examples je Klasse) 
    * Brandenburger Tor ziemlich gute accuracy
    * Average Precision für jede Klasse & Loss Funktion Diagramm
    * Relative große Schwankungen bei Klassen
    * 120k Iterationen, 53h

**2. Next Steps**
* Triple Loss:
    * Triple Loss Fixen
    * Auf GPU zum laufen zu bringen (ohne Nils Hack)
    * Pretrained Model laden (beim Laden (macht mehr Sinn) oder Speichern überschreiben)
    * --> Parameter beim Laden (strict = false) dann kann der Layer geladen werden 
    * Evaluieren ob Triple Loss besser ist
* Präsentation vorbereiten - Freitag 19.1.2018 10:30