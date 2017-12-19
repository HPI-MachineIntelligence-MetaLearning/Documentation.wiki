**1. Update**

- Web-App soweit fertig
- Simples CNN trainieren (mit Chainer)
    - Probleme: 
        - Resize (bestimmte Bild-Größe) wandelt die Bildwerte in ints um (floats brauchen wir) immer resize? oder cropping?
        - manche Bilder haben nur einen channel (graustufe? trotzdem farbig)
- **AlexNet ist besser & einfacher** → ausprobieren
- Input 224x224

**2. Allgemein**

- Eine SSD-Architektur mit 2 Tasks (Bounding Boxes & img Classification) schwieriger aber besser
    - Implikation: den web-labeler mit der Funktionalität ausstatten, labels zu den BBoxes zu sichern (for now: ‘other building’ default?) 
    - oder doch Data-Labeler von letzten Jahr verwenden und anpassen?
- Learning Rate Update mit mehreren Epochen oder Learning Optimizer Adam (dann muss man das Update nicht selber machen) 

**3. Next Steps**

- Training mit AlexNet
- Web-App ausbauen mit Label für die BoundingBoxes oder anderes Tool verwenden (LabelImg, Vorjahr)
- Alle sollen sich mit training beschäftigen
