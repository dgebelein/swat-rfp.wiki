
## Der Swat-Arbeitsordner

Swat generiert beim ersten Programmstart ein Datenverzeichnis mit einer vorgegebenen Struktur. Alle Daten, die Swat liest, schreibt oder bearbeitet, werden innerhalb dieses Systems an vorgegebenen Orten erwartet, 

Swat übernimmt selbstständig die Verwaltung der Dateien, ein Eingreifen des Nutzers ist im Normalfall nicht nötig. Trotzdem ist es wichtig zu wissen, wo die Daten abgelegt sind, wenn Sicherungskopien erstellt werden sollen oder wenn man sich intensiver mit der Funktionsweise des Programms  auseinandersetzen und es für eigene Experimente nutzen möchte.

Wo die Swat-Arbeitsdaten gespeichert werden, hängt davon ab, wie  Swat installiert wurde:

**1. Installation mit lokalen Daten**
Swat generiert beim ersten Programmstart im lokalen Benutzerordner ein Arbeitsverzeichnis, in das es seine Daten ablegt. Der Pfad kann - abhängig von der Betriebssystemversion  - in etwa so lauten:" C:\Users\\*MeinName*\AppData\Roaming\swat".

**2. Installation im Netz für gemeinsam genutzte Daten**
Hier liegen die Arbeitsdaten auf dem Netzwerkshare, der  in der Swat-Konfigurationsdatei eingetragen ist (siehe hierzu: [Software-Installation](./Software-Installation))



**Tipp:** In Swat bringt Sie die Schaltfläche "`Arbeitsordner mit Explorer öffnen`"  im Menüpunkt *Projekt* direkt ins Arbeitsverzeichnis.



## Die Ordner im Swat-Datenverzeichnis
Beim ersten Programmstart generiert Swat in seinem Datenverzeichnis eine Reihe von Ordnern, in denen es seine Daten organisiert

 *  "**Weather**": enthält zwei weitere Unterverzeichnisse für die Aufbereitung von Wetterdaten:
    - "Weather\Work": Arbeitsverzeichnis für temporäre Dateien beim Import von DWD-Wetterdaten - der Ordner sollte meistens leer sein.
    - "Weather\Mes":  enthält Zeitreihen mit Messdaten vom Wetterdienst. Die Dateien werden beim Wetterdatenimport verwendet  und  sind nur mit spezieller Software  einsehbar.

*  "**Reports**": Speicherort für  Protokolle, die im erweiterten- und im Experten-Modus erzeugt werden können.

*  "**Swop**": Arbeitsverzeichnis für das [KI Modul zur Modellentwicklung](). 



## Datei-Typen und Extensionen im Swat-Datenverzeichnis

| Extension                           | Datei-Inhalt                                                 |
| ----------------------------------- | ------------------------------------------------------------ |
| **.swat**                           | Swat-Projekt-Datei. Sie fasst Wetter- und Monitoringdaten, sowie spezifische Parameter zu einem Datensatz zusammen, der im Programm über "Projekt öffnen" geladen werden kann |
| **.swat-wea**                       | Wetterdaten.  Die Datei liegt im Csv-Format vor und kann somit prinzipiell auch von gängigen Tabellenkalkulationen gelesen werden. Sie sollten es jedoch möglichst vermeiden, diese Dateien mit externen Programmen zu verändern. Swat stellt stellt strenge Anforderungen an das Format dieser Daten und kann die Datei eventuell anschließend nicht mehr lesen. |
|  **.swat-mdr  .swat-mpr  .swat-mda** | Monitoringdaten für Kohl-, Möhren- und Zwiebelfliege. Bezüglich des Formats dieser Dateien gilt das Gleiche wie bei den Wetterdaten. |
| **.swat-par**                       | Parameterdatei.  Die internen Berechnungen der  Modelle lassen sich über von außen zugängliche Modellparameter steuern. Das Bearbeiten dieser Dateien sollte Modellierern und dem KI Modul zur Modellentwicklung vorbehalten bleiben. (siehe hierzu auch [Modellparameter]()) |
| **.txt**                            | Notizen. Für optionale Projektnotizen generiert Swat eine Textdatei mit dem Namen des Projektes und angehängtem "-notes.text". Sie können mit diesen Projektnotizen auch Markierungen in die Swat-Visualisierungen einfügen. (siehe hierzu auch [Einfügen von Markierungen]()) |


## Datei-Typen und Extensionen im Swop-Datenverzeichnis

| Extension | Datei-Inhalt                                                 |
| --------- | ------------------------------------------------------------ |
| .swat-par | Parameterdatei. SwopCompare erwartet seine Parameterdefinitionen für die Modell-Szenarien im Swop-Ordner, der optionale Parameterexport durch SwopReview speichert seine Parameterdefinitionen  ebenfalls hier. |
| .swop     | Anweisungsskript für Swop, dem KI-Modul zur Modellentwicklung und -optimierung |
| .swp-log  | Von Swop erzeugte Protokolldatei, wird von SwopReview  geladen und visualisiert |
| .swat-cmp | Anweisungsskript für SwopCompare, dem Visualisierungs-Tool zum Vergleich verschiedener Datensätze und Modell-Szenarien |

