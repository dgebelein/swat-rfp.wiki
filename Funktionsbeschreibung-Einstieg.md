Die Swat-Modelle haben nicht den Anspruch, Insekten-Populationen in allen Details exakt nachzubilden. Hierfür wären eine Unzahl zum Teil schlagspezifischer Eingabeparameter erforderlich. Ihre Erhebung wäre viel zu aufwändig  und sie würden die Gültigkeit der Vorhersagen lokal zu stark einschränken. Swat ist vielmehr als Entscheidungshilfe für Praxis und Beratung konzipiert und darf als solche nur auf allgemein zugänglichen und leicht zu beschaffenden Daten aufbauen. Deshalb verlangt Swat vom Programm-Nutzer lediglich, dass er Temperaturdaten zur Verfügung stellt. 

Nun sind die Swat-Modelle aber keine simplen Temperatursummen-Modelle, die lediglich Einzel-Termine als Ergebnis auswerfen, sondern sie sollen Informationen über eine Insekten-Population und ihre komplexe Dynamik für eine ganze Vegetationsperiode liefern.

## Problem

Die Modelle brauchen für ihre internen Kalkulationen außer Wetterdaten durchaus noch weitere Rechengrößen, die aber meist unbekannt oder nicht mit vertretbarem Aufwand zu ermitteln sind. Dies sind beispielsweise die Ausgangspopulation im Frühjahr, die Mortalitätsraten (abiotische Faktoren, Krankheiten, Parasiten, Räuber usw.) oder die Reproduktions- und Migrationsraten (Zu- und Abwanderung aus benachbarten Beständen). 

## Lösungsansatz
Es hat sich gezeigt, dass die Populationsdynamik der Gemüsefliegen in ihrem *chronologischen* Verlauf – also Anfang und Ende der Generationen und die Lage der Peaks – überwiegend durch die Temperatur bestimmt wird, während die unbekannten Schätzgrößen maßgeblich für die *quantitativen* Eigenschaften (die Höhe der Peaks) verantwortlich sind.

Die Modelle berechnen mit fiktiven Voreinstellungen und groben Schätzwerten für die unbekannten Größen eine Populationsmatrix, die aber zunächst noch eher abstrakter Natur ist. Es schließt sich ein mehrstufiger Prozess an, in dessen Verlauf sich die unbekannten Größen praktisch »herauskürzen« und an dessen Ende dann keine Individuenzahlen mehr, sondern prognostizierte Fallenfänge stehen.

Welche Schritte auf dem Weg von Wetterdaten zum Modell-Output notwendig sind, ist unter [Funktionsbeschreibung: Grundstruktur](https://github.com/dgebelein/swat-rfp/wiki/Funktionsbeschreibung%20Grundstruktur) beschrieben