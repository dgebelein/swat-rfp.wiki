### Hintergrund

Die Modelle müssen die Dynamik einer Insekten-Populationen berechnen, ohne Informationen über die Faktoren zu besitzen, die die absolute Höhe der Population bestimmen, wie die  überwinternde Startpopulation im Frühjahr, Mortalitätsraten, Antagonisten, Nahrungsangebot und -Qualität, Vermehrungsraten, Zu- und Abwanderung usw.  Technisch gesehen sind diese Faktoren als Rechengrößen zum Kalkulieren der Populationsdynamik aber sehr wohl notwendig. Deshalb arbeiten die Fliegen-Modelle mit plausiblen Vorgaben für beispielsweise Startpopulation oder Mortalitäten und Vermehrungsraten. Die Größen sind in den Modellen so eingestellt, dass die Anzahl der zu berechnenden Individuen und damit die Rechenzeit normalerweise  im Rahmen bleibt. Für die stochastischen Modellelemente ist jedoch unbedingt für jeden Zeitpunkt des Modellierungszeitraumes  eine Mindestanzahl von Individuen notwendig. Deshalb sind die Faktoren auch so eingestellt, dass sie zumindest tendenziell eher eine Zunahme der Populationsdichten von Generation zu Generation bewirken. 

Bei drei oder mehr Generationen im Jahr und dem großen Vermehrungspotential von Insekten können sich die Individuenzahlen der berechneten [Populationsmatrix](https://github.com/dgebelein/swat-rfp/wiki/Populations--und-Altersklassen-Matrix) zwischen den Generationen dann bei entsprechendem Wetter um mehrere Größenordnungen unterscheiden. Solche Zahlen lassen sich anschließend nicht mehr sinnvoll in einer gemeinsamen Grafik darstellen. Wenn sich die Generationen dann auch noch überschneiden, dominieren die Niveauunterschiede die Kurvenverläufe und die eigentlich erwünschten Informationen wie Beginn, Höhepunkt und Ende der Generationen sind kaum noch erkennbar.

### Was bewirkt die Normalisierung?

Die Normalisierung transformiert die beim Durchrechnen der Individuen entstandene Populationsmatrix so, als ob die Individuenzahlen der einzelnen Generationen identisch wären. Die Elemente der normalisierten Matrix befinden sich so alle auf vergleichbarem Niveau und geben, spaltenweise als Kurven gezeichnet, die chronologische Dynamik mit der Abfolge der Generationen und dem Auftreten der einzelnen Entwicklungsstadien gut wieder.

- In Swat beruht die Ansicht [Populationsdynamik](https://github.com/dgebelein/swat-rfp/wiki/Ansicht-Populationsdynamik) auf der normalisierten Populationsmatrix.
- die [Quantifizierung](https://github.com/dgebelein/swat-rfp/wiki/Funktionsbeschreibung-Quantifizierung) setzt aus numerischen Gründen eine Normalisierung voraus



### Wie läuft die Berechnung ab?

Die Populationsmatrix enthält für jede Fliegen-Generation des Vegetationsjahres vier Spalten für die Entwicklungsstadien, dazu noch jeweils eine Spalte für Eiablage, aktive Fliegen und "Winterpuppen" (ein fiktives Stadium, das nur für die überwinternde Generation relevant ist), insgesamt also 7 Spalten für jede Generation (oder 28 Spalten bei 4 Generationen). Wie die Matrix aufgebaut ist und wie Sie sie in einer Tabellenkalkulation betrachten können, ist auf der Seite [Populationsmatrix](https://github.com/dgebelein/swat-rfp/wiki/Populations--und-Altersklassen-Matrix) beschrieben.

1. Grundlage ist die Startpopulation, also die Anzahl der Individuen, mit der die Simulation startet. Ihr Wert ist die höchste Zahl in der Spalte "WiPupa0". 
2. Anschließend ist für jede Generation ein Multiplikator gesucht, der die Gesamtzahl der Individuen auf diese Startpopulation skaliert.  Dafür muss für jede Generation der Wert der Startpopulation durch die Individuenzahl der Generation geteilt werden (die Anzahl der Individuen der Generation x ist die Spaltensumme  der Spalte "NewEggx"). 
3. Dieser generationenspezifischen Multiplikator wird dann auf alle Spalten und Elemente der entsprechenden Generation angewendet.