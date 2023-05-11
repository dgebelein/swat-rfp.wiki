Der Weg von Wetterdaten bis zur Prognose umfasst vier Schritte. Ab dem dritten Schritt sind allerdings zusätzlich Daten aus einem Monitoring erforderlich. Ohne diese Monitoringdaten endet die Bearbeitungskette nach Schritt 2, der »Normalisierung« und Swat bietet als Ergebnis nur die  »Populationsdynamik« mit Informationen zur chronologischen Abfolge von Generationen und Entwicklungsstadien an.

### 1. Individuen durchrechnen

Swat baut auf dem Konzept der [individuenbasierte Modellierung](https://github.com/dgebelein/swat-rfp/wiki/Funktionsbescheibung-abm) auf, d. h. es rechnet Lebenlauf und Entwicklung vieler einzelner Tiere durch.  Als Dateninput sind hierfür nur Wetterdaten nötig, für viele andere Rechengrößen werden Schätzwerte eingesetzt. Das Ergebnis dieser Berechnungen ist die [Populationsmatrix](https://github.com/dgebelein/swat-rfp/wiki/Populations--und-Altersklassen-Matrix), also eine Tabelle mit nach Entwicklungsstadium und Generation aufgeschlüsselten Individuenzahlen für jeden Tag des Simulationszeitraumes. Diese Matrix ist in ihrer Rohfassung für den Programmnutzer noch nicht nutzbar, sie ist aber die Grundlage aller weiteren Bearbeitungsschritte

### 2. Normalisierung

Die [Normalisierung](https://github.com/dgebelein/swat-rfp/wiki/Funktionsbeschreibung-Normalisierung) egalisiert in der Populationsmatrix die Individuenzahlen für die einzelnen Generationen. Dies extrahiert die chronologischen Informationen aus der Populationsmatrix. Das Ergebnis wird in Swat in der Ansicht [Populationsdynamik](https://github.com/dgebelein/swat-rfp/wiki/Ansicht-Populationsdynamik) dargestellt.

### 3. Quantifizierung

Die [Quantifizierung](https://github.com/dgebelein/swat-rfp/wiki/Funktionsbeschreibung-Quantifizierung) kalibriert die normalisierte Populationsmatrix generationenweise mit Hilfe realer Monitoringdaten. Bei der Suche nach den Kalibrierungsfaktoren kommt ein Optimierungsalgorithmus zur Anwendung.

### 4. virtuelles Monitoring

Das [virtuelle Monitoring](https://github.com/dgebelein/swat-rfp/wiki/Funktionsbeschreibung--virtuelles-Monitoring) berechnet aus der quantifizierten Populationsmatrix Fallenfänge für die Termine des realen Monitorings. Modellierte Fänge können so in der Ansicht [Vergleich/Prognose](https://github.com/dgebelein/swat-rfp/wiki/Ansicht-Vergleich-Prognose) mit den realen Fängen verglichen und zur Modellvalidierung oder durch Extrapolation zum Prognostizieren zukünftiger Fallenfänge genutzt werden.