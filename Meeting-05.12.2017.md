**1. Präsentation Feedback**

* overall ganz gut -  überdurchschnittlich
* YOLO hätten wir erwähnen sollen für SSD
* Paul hat sehr viele Fragen gestellt!

**2. Update**

* Adam verwenden wir jetzt
* MultiprocessIterator ging nicht -> Chainer Version Update
* Bekommen einen Account auf der 04-Maschine
* Meta vs. Metric Learning
    * Netztwerk das embadding für uns macht
    * lernen Gebäude die gleich sind nah beieinander, nicht gleiche weit voneinander entfernt (Cluster)
    * Network sucht nach Features in den Gebäude --> in eine gewisse Richtung embadded
    * 10 neue Beispiele die das Netzwerk nicht kennt --> sollten ein Cluster Bilder 
    * --> Ziel: weniger Bilder pro Klasse zu haben um Cluster zu bilden
* Triple Net Paper gelesen: wir wissen wo wir das nun einsetzten können
    * nur loc_loss austauschen (damit ein gewisses lambda noch da ist)
    * Plan: Zuerst Bounding Boxes, cropping, nehmen dann Feature zum Triple-Network (unser Ansatz aber auch gut zum Ausprobieren)
* Semi-Autonomes Labeln bauen wäre sinnvoll fürs Model (als Teilergebnis gut!)
* Framework bauen, Model speichern, Loss Function ausbauen etc. (zur Zeit nur im Notebook)
* Den Bilder Ausstausch mit anderer Gruppe weiter führen!
* anderen Feature Extrator als VGG verwenden -> ResNet ausprobieren
* Wie sieht der ConvLayer for dem TripleNet aus - Wie sollen die Feature aussehen? 
    * Linear/Fully Conected Layer
    * keine Feature Map sondern Vector dann








