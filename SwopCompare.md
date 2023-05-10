# SwopCompare

## Zweck und Ziel

- Skript-gesteuertes schnelles und einfaches Sichten einer beliebigen Anzahl von Swat-Datensätzen.  (Swat-Projekten)
- Für jeden Datensatz werden die Trendkurven von realem Monitoring und Modellberechnungen gegenübergestellt.
- Optionale zusätzliche Parametersätze definieren verschiedene Modell-Szenarien. Die Ergebnisse lassen sich anschließend direkt miteinander vergleichen.

![SwopCompare](https://github.com/dgebelein/swat-rfp/blob/master/img/swop-compare.png)

## Programm-Oberfläche und Bedienkonzept (Benutzerschnittstelle)

### Laden des Befehls-Skriptes

"Load Command-File" lädt ein Anweisungs-Skript. Dieses muss vorher mit einem Editor erstellt worden sein (siehe weiter unten). Die im Skript definierten Datensätze sind anschließend auf der linken Seite  auswählbar. Es ist immer genau ein Datensatz aktiv - seine Resultate sind auf der rechten Seite dargestellt. Zwischen den Datensätzen wird mit einem einfachen Mausklick umgeschaltet.

### Visualisierung der Datensätze 

Der Inhalt der Grafik auf der rechten Seite  hängt davon ab,  ob das Skript für einen Datensatz Modellszenarien enthält oder nicht: 

- Im einfachen Fall **ohne Szenarien** sind die Trends von Monitoring  und Modell-Prognose (als 'Default' mit den voreingestellten Modellparametern) zu sehen.
- **mit Szenarien** (die durch zusätzliche Parameter-Dateien im Script definiert sind) enthält die Grafik für jedes Szenario einen weiteren Trend mit der entsprechenden Prognose.
- Wetterdaten sind immer enthalten, werden aber erst durch einen Doppelklick auf ihren Legendeneintrag eingeblendet.

#### Auswahl von Datensätzen und Szenarien, Ein- und Ausblenden von Trends

- Ein Mausklick auf einen  Auswahlpunkt auf der linken Seite des Programmfensters wählt den Datensatz  mitsamt seiner Szenarien aus.
- Drehen am Mausrad scrollt durch die Szenarien (der Mauszeiger muss sich hierfür  auf der rechten Seite im Zeichenfeld befinden).
- Die Sichtbarkeit eines  einzelnen Trends wird durch einen Doppelklick auf den Legendeneintrag umgeschaltet - dies gilt auch für die Wetterdaten über der rechten Achse.
- der direkte Vergleich zweier oder mehrerer Szenarien ist möglich, wenn durch Doppelklicks auf die Legendeneinträge bisher unsichtbare Trends eingeblendet werden.

#### Popup-Infos beim Überfahren mit dem Mauszeiger

Steht der Mauszeiger über bestimmten Beschriftungen in der Grafik, werden zusätzliche Informationen eingeblendet: 

- über dem **Titel**: wenn es ein Swat-Projekt mit dem Namen des Datensatzes gibt und dieses Projektnotizen enthält, wird dieser Text angezeigt.
- über der **Legende** einer Modell-Prognose: die Anzahl der durchgerechneten Individuen und (bei den Szenarien) die vom Default abweichenden Modell-Parameter.

#### Funktionen des Kontext-Menüs

Das Kontextmenü wird entweder mit einem Mausklick der rechten Maustaste oder durch einen Klick auf die drei Linien in der rechten oberen Fensterecke aufgerufen:

- "Drucken/ Pdf erstellen" gibt den aktuellen Inhalt der Anzeige mit weißem Hintergrund aus
- die beiden "Quantifizierung"- Auswahlmöglichkeiten schalten zwischen den verschiedenen Methoden zur Quantifizierung und Fehlerwertberechnung um. (siehe hierzu auch den nächsten Absatz und den Artikel [Quantifizierung](https://github.com/dgebelein/swat-rfp/wiki/Funktionsbeschreibung-Quantifizierung))
- "normalisierte Generationen anzeigen"(siehe auch [Normalisierung](https://github.com/dgebelein/swat-rfp/wiki/Funktionsbeschreibung-Normalisierung)) verzichtet auf Quantifizierung und Fehlerwertberechnung. Die Kurve ist dann so gezeichnet, als ob jede Generation aus gleich vielen Individuen bestünde. So sind auch sehr schwach ausfallenden Generationen zu sehen, die durch den Quantifizierungsalgorithmus "herunterskaliert" werden und deshalb sonst kaum zu erkennen sind.

#### Die Bedeutung des "Eval"-Wertes in den Legenden-Einträgen

Sowohl Quantifizierung als auch Modelloptimierung durchlaufen einen Prozess, bei dem die Bewertung der Ähnlichkeit der Kurvenverläufe von berechneten Prognosen und dem realen Monitoring eine Schlüsselrolle spielt.  Zum Vergleich der Kurven wird ein Fehlerwert berechnet, der als Maß der Übereinstimmung dient. Wie dieser Wert berechnet wird, ist in [Fehlerwert-Berechnung für Modell-Evaluierung](https://github.com/dgebelein/swat-rfp/wiki/Fehlerwert-Berechnung-f%C3%BCr-die-Modell-Evaluierung) beschrieben. 

was an dieser Stelle wichtig ist:

- kleine Fehlerwerte stehen für eine bessere Anpassung 
- in der Legende ist die aktuelle Fehlerwert-Berechnungsmetode mir "R" (Fehlerrelationen) oder "B"(Fehlerbeträge) hinter dem Evaluierungswert erkennbar.
- das Umschalten von "R" auf "B" demonstriert die Auswirkung der Berechnungsmethode auf die Quantifizierung
- der Optimierungsalgorithmus in "Swop" verwendet die Berechnungsmetode "R".
- die Zahlenwerte von "R" und "B" dürfen nicht miteinander verglichen werden, weil sie auf völlig verschiedene Weise berechnet werden.
- wenn  der Bewertungszeitraum im Skript eingeschränkt wird, bezieht sich der Fehlerwert nur auf dieses Zeitintervall - der restliche Zeitbereich (in der Grafik grau!) geht nicht in die Berechnung ein.

#### Skalierung der Achsen

Befindet sich der Mauszeiger sich auf einer der Achsen, verändert das Drehen am Mausrad ihre Skalierung:

- die linke Achse (für Trends mit Monitoring und Modell-Prognosen) wird gestaucht oder gestreckt

- die rechte Achse (für Wetterdaten) wird nach oben oder unten verschoben

- bei der horizontale Zeitachse kann Anfangs- oder Endzeitpunkt verschoben werden, wenn sich der Mauszeiger rechts oder links neben der Achse befindet (auf die Form des Mauszeigers achten!)

  

------

## Anweisungs-Skript

Ein SwopCompare-Skript ist eine Textdatei im "Swop"-Arbeitsordner, die mit einem Texteditor (z. B. Notepad oder ähnliches) erstellt und bearbeitet werden kann. Der Name dieser Datei ist frei wählbar, die Dateierweiterung muss aber ".swat-cmp" sein. Das Script definiert eine beliebige  Anzahl von Simulations-Datensätzen, bestehend aus zusammengehörenden  Monitoring- und Wetterdaten (inhaltlich also im Prinzip dasselbe wie Swat-Projektdaten), sowie optionalen zusätzlichen Parameter-Dateien zur Berechnung verschiedener  Modell-Szenarien.

### Format und Inhalt des Skripts

Leerzeilen werden einfach übergangen, ein doppeltes Minus (also "--")  am Zeilenanfang kennzeichnet einen **Kommentar**, der ebenfalls nicht ausgewertet wird.

Das Skript wird strukturiert durch in eckigen Klammern stehende Anweisungen, die die darauf folgenden Zeilen einleiten:

**[Model]**  

muss die erste Anweisung im Skript sein und kennzeichnet das Fliegenmodell:

- dr = Kohlfliege
- pr = Möhrenfliege
- da = Zwiebelfliege

**[Set]**

Kennzeichnet den Beginn eines neuen **Datensatzes**.

Die **erste Zeile** des Datensatzes...

-  *muss* die Dateinamen von **Monitoring- (eingeleitet mit "#m:")** und **Wetterdaten ("#w:")** enthalten.  Beide Dateien werden von Swat beim Generieren eines neuen Projektes angelegt und können auch mit Swat bearbeitet werden. Zu beachten ist, dass sich bei den Monitoringdaten die Dateiextensionen je nach Fliege unterscheiden.
-  *kann* den Bewertungszeitraum (zur Berechnung des "Eval"-Wertes) angegeben: ("**#d:**") Die Intervallangabe enthält keine Jahreszahl und muss zwingend im Format TT.MM-TT.MM vorliegen. Sie gilt auch für die optional folgenden Szenarien. Fehlt die explizite Angabe, wird der "Eval"-Wert für das gesamte Vegetationsjahr berechnet.
-  *kann* einen Parametersatz in Form einer Parameterdatei enthalten ("**#p:**"), der gleichermaßen auch für alle optional folgende Szenarien des gleichen Datensatzes gilt. Kommt ein Parameter aus diesem Parametersatz auch in einem Szenario vor, so wird er vom Szenario-Parameter überschrieben. Dieser gemeinsame Parametersatzes kann beispielsweise für eine Temperaturkorrektur genutzt werden, die für alle Szenarien des Datensatzes gleichermaßen gelten soll.

die **nächsten Zeilen** bis zum Beginn des folgenden Datensatzes definieren **Szenarien**, die zusätzlich berechnet werden sollen. Jedes Szenario steht in einer eigenen Zeile und besteht aus zwei Anweisungen:

- "**#p**:" leitet den Namen der Datei mit dem Parametersatz des Szenarios ein
- "**#c:**"  ist optional und steht  vor einem beliebigen Text, der das Szenario beschreibt.  Der Text erscheint in der Legende des Szenarios.

Die Anzahl der Szenarien pro Datensatz ist nicht limitiert, das Umschalten zwischen den Datensätzen dauert nur bei vielen Szenarien etwas länger, weil alle zunächst berechnet werden müssen, bevor die Anzeige aktualisiert wird.

### Effektiv wirksame  Parameterwerte

- Für die erste Kurve (mit der Bezeichnung "Default") gelten die Parameterwerte, die im Quellcode des Modells definiert sind, optional überschrieben vom Parametersatz, der in der ersten Zeile des  Datensatzes mit "#p:" referenziert wird.

- Für die Szenarien gelten die resultierenden Parameterwerte der ersten Kurve, jeweils überschrieben vom im Szenario referenzierten Parametersatz
- **Achtung:** Im Unterschied zu Swat bezieht SwopCompare den Parametersatz "swat-default.swat-par", der sich im Swat-Programmordner befindet und der die im Quellcode definierte Grundeinstellung der Modelle abändern kann, nicht ein.

### Speicherorte von Wetter- Monitoring- und Parameterdateien 

Alle Dateireferenzen im Skript bestehen aus vollständigen Dateinamen mit Dateiextensionen, jedoch **ohne Verzeichnispfade**. Die Dateien werden an vorgegebenen Orten erwartet: 

- SwopCompare verwendet exakt dieselben **Wetter- und Monitoringdaten** wie Swat. Diese werden deshalb im **Swat**-Arbeitsordner  erwartet 
- die **Parameter-Dateien** zum Vergleich von Modell-Szenarien müssen sich dagegen im **Swop**-Arbeitsordners (einem Unterverzeichnis des Swat-Arbeitsordners) befinden.

### ein einfaches Skript zum Sichten von Datensätzen (ohne Szenarien)

```
[Model]
dr
--Kohlfliegenmodell

[Set] 
#m:han-2009.swat-mdr 	#w:DWD-hannover-2009.swat-wea 	
--Minimalanforderung: Monitoring- u. Wetterdaten

[Set]	  					
#m:ahlum-2014.swat-mdr	#w:ahlum-2014.swat-wea 	#d:15.09-31.12
--mit Bewertungsintervall

[Set]  			
#m:bs-em-2020.swat-mdr	#w:DWD-Braunschweig-2020.swat-wea #p:bs-para.swat-para
--mit Parametersatz

[Set]
#m:hö-2015.swat-mdr 	#w:hö-2015.swat-wea #d:01.09-10.10 #p:hö-para.swat-par		  		 
--mit Bewertungsintervall und Parametersatz

```

### ein Skript mit mehreren Datensätzen und Vergleich verschiedener Modell-Szenarien

```
[Model]
pr
-- Möhrenfliege

[Set] 
#m:bs-2019.swat-mpr 		#w:DWD-Braunschweig-2019.swat-wea 	
#p:sepdev.swat-par			#c:separate Dev-Rates für Stadien 	
#p:eqdev.swat-par			#c:gleiche Dev-Rates 
#p:hourly.swat-par			#c:Tagesgang separate Dev-Rates 
#p:hourly-eqdev.swat-par	#c:Tagesgang gleiche Dev-Rates	
-- Datensatz mit 4 Szenarien

[Set]  			
#m:bs-em-2020.swat-mpr		#w:DWD-Braunschweig-2020.swat-wea	#d:01.03-18.07
#p:sepdev.swat-par			#c:separate Dev-Rates für Stadien 	
#p:eqdev.swat-par			#c:gleiche Dev-Rates 
#p:hourly.swat-par			#c:Tagesgang separate Dev-Rates 
#p:hourly-eqdev.swat-par	        #c:Tagesgang gleiche Dev-Rates	
-- 4 Szenarien / mit Bewertungsintervall

[Set]	  					
#m:ahlum-2018.swat-mpr		#w:ahlum-2018.swat-wea 	#p:ahlum.swat-par
#p:sepdev.swat-par			#c:separate Dev-Rates für Stadien 	
#p:eqdev.swat-par			#c:gleiche Dev-Rates 
#p:hourly.swat-par			#c:Tagesgang separate Dev-Rates 
#p:hourly-eqdev.swat-par	       #c:Tagesgang gleiche Dev-Rates	
-- 4 Szenarien / mit gemeinsamem Parametersatz

[Set] 
#m:hö-2018.swat-mpr 		#w:hö-2018.swat-wea #p:hö.swat-par #d:01.03-18.07
#p:sepdev.swat-par			#c:separate Dev-Rates für Stadien 	
#p:eqdev.swat-par			#c:gleiche Dev-Rates 
#p:hourly.swat-par			#c:Tagesgang separate Dev-Rates 
#p:hourly-eqdev.swat-par	       #c:Tagesgang gleiche Dev-Rates		  		 	
-- 4 Szenarien / mit gemeinsamem Parametersatz  und Bewertungsintervall

```

### Deklaration eines Szenarios

Ein Szenario wird mit einer Swat-Parameterdatei deklariert. Für SwopCompare muss diese Datei im Swop-Ordner des Arbeitsverzeichnisses gespeichert sein und die Extension ".swat-par" haben. Im Skript wird der Name dieser Parameterdatei in der **"#p:"**- Anweisung referenziert.

Die erste Zeile besteht aus dem Modell-Qualifier in eckigen Klammern, gefolgt von den Parametern mit Wertzuweisung (jeder in einer eigenen Zeile). Es müssen nur die vom Modell-Default abweichenden Parameter enthalten sein.



```
[dr]
UseEqualDevForm 	= true
DevEqTmax		    = 30.21
DevEqTopt		    = 25.6
DevEqQ			    = 1.48
DevEqL			    = 0.018
DevEqEggKmax		= 0.25
DevEqLarvaKmax		= 0.089
DevEqPupaKmax		= 0.052
DevEqFlyKmax		= 0.057

```



