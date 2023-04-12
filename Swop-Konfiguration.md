Die Programme der Swop-Familie ( "*Swop*". "*SwopReview*", und "*SwopCompare*") nutzen  Wetter- und Monitoringdateien als Dateninput gemeinsam mit Swat. All diese Daten werden in einer vorgegebenen Verzeichnisstruktur mit dem Swat-Arbeitsordner als definiertem Ausgangspunkt erwartet.Dies erleichtert die Interaktion mit den Programmen und das Erstellen von Anweisungs-Scripts, weil keine expliziten Verzeichnispfade mehr angegeben werden müssen. 
Allerdings müssen sich auch alle Programme über diesen Ausgangspunkt einig sein:

Wenn _Swat_ für einen **einzelnen Nutzer** eingerichtet wurde, verwenden auch die _Swop_-Programme die Default-Einstellungen und es ist keine weitere Aktion notwendig.

Wurde _Swat_ dagegen so installiert, dass die **Daten gemeinsam im Netz** genutzt werden , müssen auch die Swop-Programme über den Netzwerk-Share informiert werden, der als Arbeitsordner dient.

Für _Swat_ ist in diesem Fall  der Pfad des Arbeitsordners der Datei "Swat.exe.config"  im Abschnitt "DataFolder" hinterlegt.  Sie finden diese Datei im Programmverzeichnis und können sie mit einem Texteditor, wie  z. B. dem Windows Editor öffnen. 
Lesen Sie hierzu auch [Swat Installation](https://github.com/dgebelein/swat-rfp/wiki/Swat:-Software-Installation).
Die "_Swop_"-Programme haben jedoch keinen Zugriff auf diese Datei und benötigen deshalb ein gesondertes Konfigurations-File.

Erstellen Sie zu diesem Zweck im Programm-Verzeichnis mit einem Texteditor die Datei "Swop.cfg" und geben Sie hier in die erste Zeile "[SwatDir]" und in die zweite Zeile den Pfad des Swat-Arbeitsordners ein. 
Beispiel:

```
[SwatDir]
\\MeinServer\PublicSwatData

```



