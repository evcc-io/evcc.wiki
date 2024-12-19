# Netzladung der Hausbatterie

Ein anderes "Kostal Plenticore"-Template übernimmt die Funktionen Batteriesperre und Netzladung, siehe auch:

https://docs.evcc.io/docs/devices/meters#plenticore-hybrid-gen2

Es ist grundsätzlich für die aktuellen Kostal Plenticore Wechselrichter (G1/G2/G3) anwendbar. Anhand der Informationen auf der Webseite des Wechselrichters können die Details abgelesen werden `http://wechselrichter-ip/de-de/#/info`:

![image](https://github.com/user-attachments/assets/3eccb127-5e33-4f20-ac10-fd4ba55ad057)

Die Softwareversionen repräsentieren dabei den Wechselrichter-Typ (ohne Gewähr!):
* G1: 01.x 
* G2: 02.x
* G3: 03.x

Die Versionen 0.130.8 bis 0.130.13 haben die Netzladung zwischenzeitlich mit dem bisherigen Template "kostal-plenticore" ermöglicht, es gibt aber einige wenige inkompatible Systeme, die mit der Implementierung Probleme haben, siehe auch:

https://docs.evcc.io/docs/devices/meters#plenticore-hybrid

Die Umstellung auf die experimentelle Netzladungsfunktion liegt beim Anwender, und zwar durch die Auswahl des entsprechenden Templates.

Wird nicht umgestellt, ist die Batteriesperre möglich, aber keine Netzladung. Das entspricht dem Verhalten vor Version 0.130.8.
Das ist aktuell ein notwendiger Kompromiss. Die Ursachen sind bisher nicht ersichtlich geworden.

In einer UI basierten Batterie-Konfiguration heißt das Template "Kostal Plenticore Hybrid (Gen2)" und muss ggf. anstelle des vorherigen Templates eingerichtet werden. Die experimentelle Einstellung im UI hat Priorität vor der Konfiguration in der evcc.yaml. Hierbei auf Eindeutigkeit achten, eine Batterie sollte auch nur einmal konfiguriert werden!

**Voraussetzungen:**
1. prüfen, ob die externe Modbussteuerung aktiviert ist (Handwerkerzugang!)
2. Watchdog prüfen - in der evcc.yaml bzw. im UI passend zur Einstellung am Wechselrichter einstellen (z.B. 60s):
`http://wechselrichter-ip/de-de/#/service/battery`

![image](https://github.com/user-attachments/assets/049132d7-9939-48f1-a6c8-b725704b43f5)

3. das Template für die Netzladung (siehe Link oben) konfigurieren

4. bei Bedarf Batteriesperre und die experimentelle Netzladungsfunktion in EVCC aktivieren
  * Konfiguration - Hausbatterie - "Verhindere Entladung im Schnell-Modus und bei geplantem Laden."
  * Konfiguration - Allgemeines - "Experimentell an"


Nach der Konfiguration prüfen, ob:
* die Netzladung (Netzladungskosten setzen) oder Batteriesperre (Ladepunkt: aktiv, schnell)

![image](https://github.com/user-attachments/assets/aed9b960-04b1-4ada-9ba1-5251578c1256)

* während der Netzladung prüfen, ob aus dem Netz in die Batterie gespeichert wird (nach wenigen Minuten bis zum Maximalwert)

![image](https://github.com/user-attachments/assets/63c22a37-32ba-410f-86b8-784a6ac417d9)

Der Start der Ladung kann etwas Zeit in Anspruch nehmen! 


Nach der Netzladung - nur wenige Minuten, zur Probe:
* prüfen, ob die Entladungsleistung der Batterie wieder zum benötigten Strombedarf passt und der Netzbezug vermieden wird

![image](https://github.com/user-attachments/assets/854c0052-4381-43d2-8e7b-99f77a38408e)


Die Ladeleistung verringert sich langsam, bis nach wenigen Minuten wieder entladen werden sollte.

**Achtung:** Sollte der Netzbezug nach Batteriesperre oder Netzladung nicht ausgeglichen werden, funktioniert die Umschaltung des Wechselrichters in die interne Batteriesteuerung nicht und es sollte auf das andere Template (ohne Netzladung) zurückgestellt werden!

_Um die Entladungsleistung wiederherzustellen, ist eine Umschaltung in den Modus "interne Batteriesteuerung" kurzzeitig, bzw. ein Neustart des Wechselrichters, notwendig._

Für eine Analyse sind die Modbus-Register 1042 (minsoc) und 1028 (relative Ladeleistung) interessant. _Die Schutzfunktion des Wechselrichters erhöht im Winter ggf. dynamisch den Mindestladestand der Hausbatterie, um einen kritischen Ladezustand und häufige Zwangsladung zu vermeiden._

Im Sinne der wirtschaftlichen, nachhaltigen und sicheren Netzladung sind die Ladungsverluste und Vorgaben zu berücksichtigen!

PS: in der Diskussion #16965 und weiteren lohnt sich das Nachschlagen! 