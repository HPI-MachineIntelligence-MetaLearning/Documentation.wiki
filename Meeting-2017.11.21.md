## **1. Update**
### Daten:
* Daten vom letzten Jahr inkonsistenz
    * Ordnername ist label
    * Können eventuell verwendet werden
        * Labels nein!
        * Bilder können wir wiederverwenden als Sehenswürdigkeiten
* Flickr Data-Crawler kann nun verwendet werden
* LabelImg läuft bei allen
* Wie kommen wir an Bilder mit mehreren Sehenswürdigkeiten?
* Klasse “Buildings” für normale Gebäude
* Bildgröße (vorm trainieren?)
### ChainerCV
* ChainerCV Repo aufgesetzt (SSD schon vor implementiert)
* XML Daten sollte klappen
* im Example Folder Anleitung
* Nachimplementiert vom Original Paper
### Triple Network
* Loss Function an 3 Netzwerken
* SSD bisschen auseinander nehmen
* nur Subkategorie included
### DSSD
* 2 Monate alt
* deconvolutional SSD

### Fragen
Annahme: Wir trainieren SSD komplett und schneiden es ab
Wenn ja - wo schneiden wir ab?
Reicht VGG Teil oder im zweiten Teil MultiBox abschneiden
→ nach dem letzten fully connected layer, eine SSD, 3 Bilder, TripleLoss Function in Chainer implementiert


## **2. Allgemein**
1. zuerst mit SSD pretraining damit Parameter besseren initial Wert
    * Ausgabe/Feature besser
2. Pretrained Layers als initial Wert, → TripleNet Optimization
    * TripeLoss ist ein Abstand
    * ThresholdWert vergleichen
3. Loss-Teil auslassen und Ausgabe von SSD  wieder als Eingabe für Classification
    * Data-biased Problem
4. alte klasse 10k Bilder, neue Klasse 10 Bilder → problematisch
    * Besser: gar nicht neu trainiere, man kann sagen Bild gehört nicht zu der Klasse

**Hauptziel:**
SSD mit Triple Net verstehen und anwenden können

## **3. Next Steps**

* Crawler anschmeißen
* Labeln 
    * Bilder aus dem letzten Jahr
        * Theresa: Siegessäule, Branburgertor
        * Nils: Rotes Rathaus, Reichstag, Berliner Dom
        * Paul: Fernsehturm, Funkturm
        * Siegfried: None
    * normale Buildings
    * Bilder auf Server speichern
    * XML == Img Name
* ChainerCV 
    * XML parsing
    * Fehler beim Training herausfinden
    * fully-connected Layer finden (wie lässt sich die Architektur am besten für Triple-Net anpassen?)
    * **Trainingskurve**
* Triple Network aufsetzen
* Zwischenpräsentation (15 min + 10 min Diskussion)
    * Motivation
    * Grundlagen
    * unsere Idee/Konzept (Roadmap)
    * DSSD
    * Triple Network
    * Related Work


