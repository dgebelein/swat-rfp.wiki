

Ein "Populationsmonitoring", wie es für die Modellevaluierung in der Entwicklungsphase gebraucht wird, unterscheidet sich im Ziel von einem "Befallsmonitoring" für die Anwendung von Schadschwellen: 

- Das **Befallsmonitoring** soll die Befallsdichte an einem konkreten Pflanzenbestand ermitteln, um eventuelle Ertragsausfälle abzuschätzen und daraus Notwendigkeit und ggf. Zeitpunkt von Gegenmaßnahmen zu bestimmen. Sollten die Fangzahlen variieren, ausgelöst durch veränderte Attraktivität der Fallen/Pflanzen, beispielsweise  durch Pflanzenwachstum oder Konkurrenz durch Nachbarbestände, so ist dieser Effekt gewünscht, weil er das sich wandelnde Gefährdungspotential direkt widerspiegelt.

- Das **Populationsmonitoring**  soll Informationen über eine Insektenpopulation liefern – und dies unabhängig von dem Pflanzenbestand, in dem das Monitoring stattfindet. Wenn die Fangzahlen (nur) die Population repräsentieren sollen, darf sich an der Attraktivität der Fallen/Pflanzen – auch in Relation zu konkurrierenden Pflanzenbeständen in der Nachbarschaft – möglichst wenig ändern. 
  Dabei stört eine langsame Zu- oder Abnahme der Attraktivität weniger, weil sie durch den [Quantifizierungs-Algorithmus](https://github.com/dgebelein/swat-rfp/wiki/Funktionsbeschreibung-Quantifizierung) herausgerechnet wird. Unbedingt zu vermeiden sind aber abrupte Änderungen der Attraktivität (z. B. durch Wechsel von Monitoring-Pflanzen / -Bestand) mit plötzlichen Peaks oder Einbrüchen bei den Fangzahlen, die nichts mit der Entwicklungsphysiologie der Fliegen zu tun haben und deshalb auch nicht modellierbar ist. 

## das ideale Monitoring für die Evaluierung:

- auf einer hinreichend großen Fläche, abseits von anderen Wirtspflanzenbeständen (keine Zu- und Abwanderung)
- eine Kultur mit möglichst langer Standzeit bringt Kontinuität
- möglichst immer an den gleichen Pflanzen.
- kein satzweiser Anbau (mit jedem neuen Satz verdichtet oder verdünnt sich die Population und ändert sich die Attraktivität der Fangpflanzen relativ zur Konkurrenz schlagartig)
- auf Verfrühungsflächen in der Nähe achten (Überwinterungsstadien befinden sich auf den Kulturflächen vom Vorjahr)
- sorgfältige Dokumentation der Rand- und Rahmenbedingungen (auch auf Anbau und Aktionen in der Nachbarschaft achten)
- bei der Kohlfliege:  'Sandmethode' statt  Filzringe und nicht in einer Kultur mit aufliegenden Blättern (siehe auch [Kohlfliegenmonitoring für Modellkalibrierung](https://github.com/dgebelein/swat-rfp/wiki/Kohlfliegenmonitoring-f%C3%BCr-Modellkalibrierung))
- bei der Möhrenfliege: Für die erste Generation können Klebetafeln in der umliegenden Vegetation nützlich sein (siehe auch [Biologie Möhrenfliege](Biologie-Möhrenfliege))
- **ganz wichtig:** fassen Sie nicht die Monitoringdaten verschiedener Standorte zu einem Datensatz zusammen

## Worauf kommt es beim Vergleich der Kurven an?

Reales und prognostiziertes Monitoring werden in _Swat_ im Menüpunkt "Vergleich/Prognose", sowie in den Tools zur Modellentwicklung _SwopCompare_ und _SwopReview_ als Kurvenverlauf zum visuellen Vergleich gegenübergestellt. Dabei kommt es darauf an, dass die beiden Kurven möglichst **formhomogen** sind, d. h.

- Beginn und Ende der Generationen, sowie die *Lage* der Peaks sind wichtig

- weniger wichtig ist die absolute Höhe der Peaks

Für die  KI-Module zur Modelloptimierung reicht der eher subjektive visuelle Kurvenvergleich nicht aus. Hier muss ein [Fehlerwert](https://github.com/dgebelein/swat-rfp/wiki/Fehlerwert-Berechnung-f%C3%BCr-die-Modell-Evaluierung) berechnet werden, der die Ähnlichkeit beider Kurven als quantitatives Maß angibt.