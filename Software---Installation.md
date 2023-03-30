# Software-Installation

## Systemvoraussetzungen

Swat läuft unter Windows und benötigt das .NET-Framework in der Version 4.6 oder höher. Diese Software-Bibliothek ist Bestandteil des Windows-Betriebssystems ab Windows 10, so dass Swat hier ohne weitere Voraussetzungen laufen sollte. Ältere Windows-Installationen können eventuell auch noch mit Framework-Versionen vor 4.6 ausgestattet sein, sie lassen sich aber problemlos nachrüsten – wenden Sie sich gegebenenfalls an Ihren Systemadministrator.

## Lokale Installation für einen einzelnen Nutzer

Swat braucht keine gesonderte Installationsroutine, »entzippen« Sie einfach die Datei »Swat.zip« in einen Ordner Ihrer Wahl. Ein Doppelklick auf »Swat.exe« startet dann das Programm.

## Installation im Netz

Auch hier besteht die Installation eigentlich nur aus dem Auspacken der »Zip-Datei« in einen Netzwerkordner, wobei der vorgesehene Nutzerkreis natürlich die Berechtigungen »Lesen« und »Ausführen« für den Share erhalten muss.

Nachdem die Programmdateien im Netz zur Verfügung gestellt wurden, ist noch zu unterscheiden, ob die Swat-Arbeitsdaten und -Ergebnisse privat und lokal für jeden einzelnen Nutzer bleiben oder ob alle Nutzer die Daten gemeinsam einsehen (und bearbeiten) können sollen:

#### 1. Programm im Netz - Daten lokal für einzelne Nutzer:

In diesem Fall ist keine weitere Aktion nötig. Swat generiert beim ersten Programmstart im lokalen Benutzerordner ein Arbeitsverzeichnis, in das es seine Daten ablegt. (Die Schaltfläche Arbeitsordner mit Explorer öffnen im Menüpunkt Projekt öffnet dieses Verzeichnis.)

#### 2. Programm im Netz - Daten gemeinsam im Netz nutzen:

Hier ist zunächst ein Netzwerk-Share mit den Berechtigungen »Lesen« und »Schreiben« für den vorgesehenen Nutzerkreis einzurichten.

 Anschließend muss dieses Verzeichnis in der Swat-Konfigurationsdatei eingetragen werden:
Gehen Sie dafür in den Ordner, der die Swat-Programmdateien enthält und öffnen Sie die Datei »Swat.exe.config« mit einem Text-Editor (z. B. Notepad). Suchen Sie den Abschnitt

```
<setting name="DataFolder" serializeAs="String">
 	<value />
</setting>

```

… und tragen Sie den Namen des Netzwerkshares ein. 




 Wenn der eingerichtete Share  »\\\\MeinServer\PublicSwatData« ist,  muss der Abschnitt genau so aussehen:

```
<setting name="DataFolder" serializeAs="String">
   <value>\\MeinServer\PublicSwatData</value>
</setting>
```



## Aufrufparameter und Funktionalitätsmodus

Swat kennt drei Betriebsmodi, die sich durch verschiedene Funktionalitäten auszeichnen. Ein optionaler Parameter, der beim Programmstart übergeben wird, entscheidet über den Funktionalitätsmodus: 

##### 1. Standardmodus

Ein Doppelklick auf »Swat.exe« oder ein Programmaufruf ohne zusätzliche Parameter startet Swat im Standardmodus, der alle elementaren Grundfunktionen, wie Dateneingaben und Berechnung von Prognosen und Populationsdynamiken zulässt.

##### 2. Erweiterter Modus – Parameter » -e «

Der erweiterte Modus schaltet den Import von Modellvariablen frei und ermöglicht das direkte Verändern einiger Modellvariablen, die vor allem die Aufarbeitung der Wetterdaten betreffen.

##### 3. Experimentiermodus – Parameter » -x «

Der Experimentiermodus ist für Nutzer, die sich für die Modellierung an sich interessieren. Hier sind Menüpunkte freigeschaltet, die Ausgaben systeminterner Zwischenergebnisse ermöglichen. Darüber hinaus können alle Modellvariablen verändert und die Modelle mit einem intelligenten Optimierungsalgorithmus angepasst werden.




***

Am einfachsten übergeben Sie den Parameter, indem Sie eine Verknüpfung auf dem Desktop generieren und in deren Eigenschaften-Dialog im Eingabefeld »Ziel« hinter den Aufrufpfad den Parameter schreiben (also »...Swat.exe -e« oder »...Swat.exe -x«).


![](https://github.com/dgebelein/swat-rfp/blob/master/img/desktop-link.png)

