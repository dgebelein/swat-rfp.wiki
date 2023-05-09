

Die Fehlerwertberechnung vergleicht die Kurvenverläufe von realem Monitoring mit den Modell-Vorhersagen. Der Fehler- (oder Evaluierungs-)  Wert beschreibt die Ähnlichkeit beider Kurven als Zahl und ist ein numerisches quantitatives Maß für die Güte des Modells. 

## Der Fehlerwert wird wo benötigt?

1. **Quantifizierung der Populationsmatrix mithilfe von Monitoring-Daten**
Hier geht es um die Suche nach den Skalierungsfaktoren für jede Generation, die auch bei sich überlappenden Generationen das Niveau der  Modell-Vorhersage bestmöglich an die Fallenfänge durch das Monitoring  adaptiert - der Fokus liegt also primär auf der Höhe der Kurven

2. **Modell-Optimierung durch Adaption der Modellparameter**
Hier ist das Ziel die richtige Vorhersage von Generations-Beginn und -Ende, sowie die Lage der Peaks (aber nicht unbedingt ihre genaue Höhe).

Für beide Aufgaben wird das Nelder-Meade-Verfahren eingesetzt. Dieses braucht einen numerischen Fehlerwert, der bei der Suche nach den optimalen Variablen die Richtung weist. Das Verfahren ist dabei nicht an eine bestimmte Methode der Fehlerwert-Berechnung gebunden. Wichtig ist nur, dass der Fehler mit besserer Anpassung kleiner wird, d. h. das Ziel der Suche wird schlussendlich durch die Methode der Fehlerwert-Berechnung definiert und muss sich in ihr repräsentieren.



## Berechnungsmethode

Ausgehend von den Terminen des realen Monitorings wird in der Populationsmatrix des Modells ein virtuelles Monitoring durchgeführt. Dadurch erhält man für jeden Monitoringtermin ein Wertepaar aus realem und prognostiziertem Fallenfang, dessen Zahlen im Idealfall möglichst nahe beieinander liegen sollten. Die Aufgabe ist also vergleichbar mit der Bestimmung des Determinationskoeffizienten (R-Quadrat)  bei der Berechnung einer Regressionsgeraden.

Die bei der Regressionsrechnung häufig verwendete Berechnung der Fehlerquadratsumme (also die Summe aus den Quadraten der Differenz von realem und virtuellem Monitoring für jeden Termin) ist aber sehr anfällig für Ausreißer, die beim realen Monitoring häufig zu beobachten sind (siehe hierzu auch [Monitoring für die Modellentwicklung](https://github.com/dgebelein/swat-rfp/wiki/Monitoring-f%C3%BCr-die-Modellentwicklung)) und die den Gesamtfehler dominieren würden.

Für die **Quantifizierung** werden deshalb die Fehlerbeträge aufsummiert. Dies legt den Fokus auf Übereinstimmung in der Höhe, schwächt aber den Einfluss einzelner Ausreißer etwas ab.

Die Fehlerwertberechnung für die **Modell-Optimierung** rechnet degegen mit Summe der Fehlerrelationen: Hierzu wird zu beiden Werten des Wertepaares jeweils 1 addiert, um Divisionen durch 0 zu vermeiden und anschließend der größere durch den kleineren Wert geteilt. So leisten bereits kleine Abweichungen bei den niedrigen Fangzahlen, wie sie zu Beginn und Ende einer Generation zu beobachten sind,  adäquate Beiträge zum Gesamtfehler.

Bei beiden Methoden ergibt sich der Gesamtfehler aus der jeweils berechneten Summe, geteilt durch die Anzahl der Termine. Eine präzise Übereinstimmung  von Realität und Vorhersage würde bei den Fehlerbeträgen einen Wert von 0, bei den Fehlerrelationen den Wert von 1 ergeben.

## Umschalten zwischen den Fehlerwert-Berechnungen

In der Voreinstellung arbeitet die Quantifizierung mit den Fehlerbeträgen, die Modelloptimierung mit den Fehlerrelationen, an einigen Stellen in den Programmen kann aber zu Test-und Anschauuungszwecken zwischen den Methoden umgeschaltet werden. Die aktuell verwendete Methode wird dann an einem "R"oder "B" in der Legende oder im Titel der Grafik angezeigt. Zu beachten ist jedoch, dass die resultierenden Zahlen aufgrund der verschiedenen Berechnungsmethoden  verschiedene Metriken besitzen und nicht miteinander verglichen werden dürfen.