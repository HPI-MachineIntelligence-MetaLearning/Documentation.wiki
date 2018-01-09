**1. Update**
* Datunaustausch mit der anderen Gruppe
* CUDAKernel Launch failed  -> Multiprocess Iterator geht nicht
    * Color Convertion rausnehmen, Auswirkungen anschauen
    * Single Process Iterator geht
* Semi-Autmated Labeling funktioniert fast
* Triple-Loss:
    * 3D Matrix als Result -> auseinander ziehen, groupen beim label (theoretisch)
    * [PAUL tbc]

**2.Next Steps**
* Labeln
* Daten von der anderen Gruppe
* None ist schwierig -> treshold für confidence, None aus training rausnehmen
* Semi-Automated Labeling fertig bauen (XML?)