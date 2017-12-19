**1. Vorbereitung**

* Fragen:
    * Cropping und Distortion rausnehmen?
* Warum haben wir noch immer kein Tripple Loss?:
    * Architektur wurde gebaut
    * keine Zeit
* Findings:
    * Diagramm mit Learning Rate
    * Adam, SGD (anschauen!)
    * Repo für Notebooks Code
    * Architektur sinnvoll gebaut (Triple Loss könnte man nun anfangen)
    * Semi-Automated Labeling 

**2. Update**
* Repo für Notebooks Code
* Multiprocessing funktioniert noch immer nicht
   * im Code von ChainerCV
* Overfitting wenn wir Cropping und Distortion rausnehmen
    * können es aber ausprobieren!
* Iterationen starten super hoch und gehen auf 0.09 runter (machen nichts mehr, Prozesser Auslastung ist 0)
    * Atop (Disk-Usage) anschauen
* Pillow
* Semi-Automated Labeling funktioniert 
* Diagramm mit Trainings Rate
* SSD Vorstellung: 2 Loss Functions, LocLoss lassen wir, ConvLoss mit TripleLoss austauschen (ConvLoss aufpassen: Anzahl der KLassen werden predicted, wir wollen es in einem hochdimensionalen Raum machen --> letzten Layer größer machen)

* Andere Gruppe: 2 verschiedene Netwerke (1 SSD für detection & bboxes & rauscroppen, 1 für training)

**3. Next Steps**
* SSD Bild mit Bounding Boxes und Classification Ergebnissen (mehreren Klassen und Bildern, Bboxen & Labeln)
* Triple Net einbauen
* Loss ist interessant, wie der sich entwickelt (Evaluater Bauen (Chainer extension) der bekommt das gleiche wie fürs trainieren, evaluiert pro Epoche, ValidationSet als Evaluater --> extra Loc zum plotten)
