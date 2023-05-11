

Die Swat-Modelle sind individuen-basierte (syn. 'agenten-basierte') Modelle, d. h. es wird der Lebensgang einzelner Tiere mit jeweils eigenen, voneinander abweichenden Eigenschaften durchgerechnet. 
Nun sind Einzelschicksale von Fliegen aber keine Informationen, die für die Praxis sonderlich interessant wären. Erst durch die Kalkulation sehr vieler Individuen, die regelmäßig ihren Status dokumentieren und die anschließende Aufbereitung der resultierenden Rohdaten wird aus diesen Lebensläufen eine virtuelle Population, die verifizierbare Aussagen und Vergleiche mit realen Beobachtungen  aus einem Monitoring zulässt. 

Der Statusbericht  eines Individuums besteht daraus, dass es sich an jedem Tag seiner Existenz in eine Art Strichliste mit Feldern für Entwicklungsstadium, Generationenzugehörigkeit und physiologisches Alter einträgt.  Diese 'Strichliste' ist die Datengrundlage für alle weiteren Berechnungen und Darstellungen. Sie wird zunächst in zwei Matrizen (Tabellen) aufgeteilt, die weiteren Verarbeitungsschritten zugeführt werden. Beide Matrizen lassen sich auch als Datei zur Ansicht in diversen Tabellenkalkulationen speichern:

## Populationsmatrix

Die Matrix enthält für jede Kombination aus Entwicklungsstadium und Generation eine Spalte und für jeden Kalendertag eine Zeile. Die Zellinhalte repräsentieren Individuenzahlen. Der Tabelle lässt sich also für jeden Kalendertag entnehmen, wieviele Eier, Larven, usw. für erste, zweite, dritte, usw. Generation errechnet wurden. Die bei der Simulation entstandene Rohdatenmatrix hat zunächst noch einen begrenzten Informationsgehalt, weil sich die Zahlen für die Generationen um (unrealistische) Größenordnungen unterscheiden können. Nach einem [Normalisierungsprozess](https://github.com/dgebelein/swat-rfp/wiki/Funktionsbeschreibung-Normalisierung), der die Individuenzahlen der einzelnen Generationen egalisiert, lassen sich der Matrix aber schon die wesentlichen chronologischen Informationen wie Beginn, Höhepunkt und Ende der Generationen entnehmen. Ein weiterer Arbeitsschritt, die [Quantifizierung](https://github.com/dgebelein/swat-rfp/wiki/Funktionsbeschreibung-Quantifizierung) mithilfe realer Monitoringdaten, skaliert die Zahlen anschließend generationenspezifisch so, dass Berechnungen und reales Monitoring direkt miteinander vergleichbar sind. Erst jetzt ist der Output evaluierbar und für Prognosen und Modelloptimierung zu gebrauchen.

**Ausgaben und Darstellung:**

- in Swat visualisiert der Menüpunkt "Populationsdynamik" die normalisierte Populationsmatrix als Kurvendiagramm.

- Die Datei-Ausgabe ist über das Kontextmenü in der Darstellung 'Populationsdynamik' in der Form von Rohdaten oder als normalisierte Tabelle möglich. Die Werte-Tabelle wird nach Auswahl des Menüpunktes ohne weitere Rückfrage im Ordner "Reports" des Swat-Arbeitsverzeichnisses im "csv"-Format abgelegt und kann mit jeder Tabellenkalkulation geladen werden.

 **Wie  ist die Tabelle zu lesen?**

Die Spalten sind beschriftet mit einer Bezeichnung für das Entwicklungsstadium, gefolgt von einer Zahl, die die **Generation** angibt. Die Tabelle enthält für jeden Kalendertag eine Zeile. Die Zellinhalte sind dann die Anzahl der Individuen der Generation 0 bis x, die sich für den jeweiligen Tag im entsprechenden Stadium befinden. 
Die Zellinhalte bis zum Simulationsstart im Frühjahr sind grundsätzlich mit "0" belegt. Die Rohdaten-Tabelle beinhaltet die vom Modell berechneten Individuenzahlen, die immer ganzzahlig sind, die optional anzufordernde normalisierte Tabelle ist so berechnet,  als ob jede Generation aus gleich viele Individuen bestünde - ihre Werte sind Gleitkommazahlen.

ergänzende Anmerkungen:

- "WiPupa" ist das Überwinterungsstadium (nur hier ist die Generation 0 belegt, der erste Wert dieser Spalte ist die Startpopulation)
- der Generationenzähler wird immer beim Übergang Puppe -> adulte Fliege inkrementiert (dies ist zwar biologisch nicht richtig, entspricht aber dem üblichen Sprachgebrauch).
- "NewEgg"-Spalten enthalten die Eiablagen
- "ActiveFly"-Spalten  enthalten die um die Flugaktivität bereinigten "Adult"-Spalten
- die Zellinhalte der "NewEgg"- und"ActiveFly" -Spalten werden für das [[virtuelle Monitoring](https://github.com/dgebelein/swat-rfp/wiki/_new)]() verwendet



## Altersklassenmatrix

Die Matrix enthält, mit einer Zeile pro Kalendertag, für jedes Entwicklungsstadium vom Ei bis zur adulten Fliege zehn (für Eier nur fünf) Spalten, die die gesamte Entwicklung des jeweiligen Stadiums in gleich große Abschnitte einteilen . Die Zellinhalte sind dann die Anzahl der Individuen, die sich einem bestimmten Entwicklungsstadium und biologische Alter befinden. Jede Zeile ist also eine Momentaufnahme der Altersstruktur der Population für einen Termin. Weil es sich hier um normalisierte und nicht um kalibrierten Individuenzahlen (siehe oben) handelt, liegt der Informationsgehalt der Zahlen nicht in ihrem absoluten Wert, sondern in ihrer Relation zueinander.

 **Ausgaben und Darstellung:**

- in Swat visualisiert der Menüpunkt "Populationsdynamik"  in einer zweiten  Darstellung  die Altersklassenverteilung für ausgewählte Termine  (also jeweils eine Zeile der Matrix) als Säulendiagramm.

- Die Datei-Ausgabe ist über das Kontextmenü in der Darstellung "Altersklassen" möglich. Die Werte-Tabelle wird nach Auswahl des Menüpunktes ohne weitere Rückfrage im Ordner "Reports" des Swat-Arbeitsverzeichnisses im "csv"-Format abgelegt.

**Wie  ist die Tabelle zu lesen?**

Die Spalten sind beschriftet mit einer Bezeichnung für das Entwicklungsstadium, gefolgt von einer  fortlaufenden Zahl, die die **Altersklasse** angibt. (Bitte nicht verwechseln mit der Generationen-Zahl in der Populationsmatrix). 
Jede Altersklasse umfasst 10% (bei den Eiern 20%) der Gesamtentwicklung für ein Stadium, der Zellinhalt ist die Anzahl der Individuen, die sich im entsprechenden Entwicklungszustand befinden.  Die Tabelle enthält für jeden Kalendertag eine Zeile mit einer Momentaufnahme der Populations-Altersstruktur.

ergänzende Anmerkungen:

- die "AestPup"-Spalten enthalten die Puppen, die in [[Ästivation](https://github.com/dgebelein/swat-rfp/wiki/_new)]() (Sommerruhe) verharren. In der Bildschirmgrafik sind sie in einem helleren Farbton erkennbar.
- die Altersklassenmatrix wird aus der normalisierten Populationsmatrix  abgeleitet.