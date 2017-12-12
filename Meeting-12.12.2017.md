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
* Iterationen starten super hoch und gehen auf 0,09 runter (machen nichts mehr, Prozesser Auslastung ist 0)
    * Atop (Disk-Usage) anschauen

