Der Weg von Wetterdaten bis zur Prognose umfasst vier Schritte. Ab dem dritten Schritt sind allerdings zusätzlich Daten aus einem Monitoring erforderlich. Ohne diese Monitoringdaten endet die Bearbeitungskette nach Schritt 2, der »Normalisierung« und Swat bietet als Ergebnis nur die  »Populationsdynamik« mit der chronologischen Abfolge der Generationen und Entwicklungsstadien an.

### 1. Individuen durchrechnen

Swat baut auf dem Konzept der individuenbasierte Modellierung auf, d. h. es rechnet den Leben und Entwicklung vieler einzelner Tiere durch.  Als Dateninput sind hierfür nur Wetterdaten nötig, für viele andere Rechengrößen werden Schätzwerte eingesetzt. Das Ergebnis dieser Berechnungen ist die [Populationsmatrix](https://github.com/dgebelein/swat-rfp/wiki/Funktionsbescheibung-Populationsmatrix), also eine Tabelle mit nach Entwicklungsstadium und Generation aufgeschlüsselten Individuenzahlen für jeden Tag des Simulationszeitraumes. Diese Matrix ist in ihrer Rohfassung für den Programmnutzer noch nicht nutzbar, sie ist aber die Grundlage aller weiteren Bearbeitungsschritte

### 2. Normalisierung

Die Normalisierung  egalisiert in der Populationsmatrix die Individuenzahlen für die einzelnen Generationen. Dies extrahiert die chronologischen Informationen aus der Populationsmatrix. Das Ergebnis wird in Swat im Menüpunkt Populationsdynamik dargestellt.

### 3. Quantifizierung

Die normalisierte Populationsmatrix wird generationenweise mit Hilfe realer Monitoringdaten kalibriert. Für sich überlappende Generationen kommt ein Optimierungsalgorithmus zur Anwendung.

### 4. virtuelles Monitoring

Aus der quantifizierten Populationsmatrix werden unter Berücksichtigung von Flugaktivität und zeitlichem Abstand der Kontrolltermine Fallenfänge berechnet. Die Ergebnisse können im Menüpunkt Vergleich/Prognose zur Modellvalidierung und zum Prognostizieren zukünftiger Fallenfänge genutzt werden.