**1. Vorbereitung 18.12.2017**

* Train/Test Split 80/20, random subsampeling auf specific ratio 
    * wir gehen nicht auf die Verteilung der Labels im Training/Test Split ein
* Wie viele Bilder haben wir je Klasse?
* Tripple Loss: Ohne Localization einfach, aber sinnvoll?
    * mit Localization keine Ahnung? (was passiert wenn in deinem Batch kein Tripple drin ist?)
* Aktueller Stand zum Semi-Automated Labeling
    * Frontend: 
        - [ ] Save Bounding Boxes & Labels
        - [ ] Edit Bounding Boxes & Labels
        - [ ] Automatisch einen Ordner auswählen und nach und nach Bboxes nachladen im Batch
        - [x] Batch ans Backend (preloading)
        - [x] Label richtig anzeigen
        - [x] mehrere BBoxes anzeigen
        - [x] Loading Animation
    * Backend: 
        - [x] Batch Labeling

**2. Update**
* Semi Automated Labeling sieht gut aus
* Zu wenig Bilder in manchen Klassen 
* Training/Test Split verbessern
* matplot ist nicht gut --> pillow ausprobieren
* TrippleLoss: Loc Function geht auf ein Bild, die andere auf ein Sample --> Wie kann man die vereinen? 
    * man läuft so lange bis man ein sample hat (Problem: min. 10 Iterationen nur Localazation Loss, Backprop könnte das überschreiben)
    * Zusammenführen, min. immer 10 Bilder im Batch --> Sample kann gebaut werden, Distanzen berechnen, konstate Batch für Localasation Funktion --> an Model übergeben
    * --> Ausprobieren! 
    * Wie oft optimieren wir mit TrippleLoss? 
    * Wenn TrippleLoss läuft die anderen Teile es Networks nicht laufen lassen (Stop Backprop)


Nils:
- XML Parsing, Preprocessing 
- Open CV

Paul:
- Weighted Tripple Loss mit Localization
- ? Welche Layer davor ?

Theresa:
- XML export
- Frontend
- BBox Verteilung per Klasse

Siegfried:
- kernel für color space transform (pillow maybe?)

