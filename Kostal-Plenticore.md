# Netzladung der Hausbatterie


Ein anderes "Kostal Plenticore"-Template übernimmt die Funktionen Batteriesperre und Netzladung, siehe auch:

https://docs.evcc.io/docs/devices/meters#plenticore-hybrid-gen2

## Grundsätzliches Funktionsprinzip der Batterieladung
Aufgrund Beschränkungen durch den Hersteller funktioniert die Netzladefunktion bei Kostal Wechselrichtern nach folgendem Prinzip: 
1. Evcc gibt via Modbus einen Prozentwert für die maximale Wirkleistung vor, die die Batterie lädt. Z.B. `-100%`, was dann je nach Batterie dazu führt, dass die Batterie mit der technisch maximalen Wirkleistung geladen wird. 
2. Nach Beenden der Ladung beschreibt evcc _keine_ Register des Wechselrichters mehr. Das führt dann dazu, dass im Wechselrichter ein Watchdog abläuft, der dann dazu führt, dass die interne Regelung im Wechselrichter wieder übernimmt. 

**Hierbei ist wichtig, dass kein anderes System auf den WR zugreift, da sonst unterbunden wird, dass der WR in die interne Regelung zurückfällt und die Batterie somit nicht mehr entladen wird**

## Probleme bei Wechselrichtern älterer Generationen
Leider haben bisherigen Rückmeldungen gezeigt, dass genau dies bei manchen Wechselrichtern älterer Generation nicht funktioniert. Hier kann nur der Hersteller das Problem lösen. 

Grundsätzlich ist aber das Template `kostal-plenticore-gen2` für alle Kostal Plenticore Wechselrichter (G1/G2/G3) anwendbar. Anhand der Informationen auf der Webseite des Wechselrichters können die Details abgelesen werden `http://wechselrichter-ip/de-de/#/info`:

![image](https://github.com/user-attachments/assets/3eccb127-5e33-4f20-ac10-fd4ba55ad057)

Die Softwareversionen repräsentieren dabei den Wechselrichter-Typ (ohne Gewähr!):
* G1: 01.x 
* G2: 02.x
* G3: 03.x

Die Versionen 0.130.8 bis 0.130.13 haben die Netzladung zwischenzeitlich mit dem bisherigen Template `kostal-plenticore` ermöglicht, es gibt aber einige wenige inkompatible Systeme, die mit der Implementierung Probleme haben, siehe auch:

https://docs.evcc.io/docs/devices/meters#plenticore-hybrid
<!---
Die Umstellung auf die experimentelle Netzladungsfunktion liegt beim Anwender, und zwar durch die Auswahl des entsprechenden Templates.
--->

Über die Auswahl des entsprechenden Templates, kann die experimentielle Netzladefunktion aktiviert werden.

Wird nicht das `-gen2`-Template genutzt ist nur die Batteriesperre möglich, aber keine Netzladung. Das entspricht dem Verhalten vor Version 0.130.8.
Das ist aktuell ein notwendiger Kompromiss. Die Ursachen sind bisher nicht ersichtlich geworden.

In einer UI basierten Batterie-Konfiguration heißt das Template `Kostal Plenticore Hybrid (Gen2)` und muss ggf. anstelle des vorherigen Templates eingerichtet werden. Die experimentelle Einstellung im UI hat Priorität vor der Konfiguration in der `evcc.yaml`. Hierbei auf Eindeutigkeit achten, eine Batterie sollte auch nur einmal konfiguriert werden!

## Generelle Voraussetzungen:
1. Prüfen, ob die externe Modbussteuerung aktiviert ist (Handwerkerzugang!)
2. Watchdog prüfen - in der `evcc.yaml` bzw. im UI passend zur Einstellung am Wechselrichter einstellen (z.B. 60s):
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

## Fehlersuche

**Achtung:** Sollte der Netzbezug nach Batteriesperre oder Netzladung nicht ausgeglichen werden, funktioniert die Umschaltung des Wechselrichters in die interne Batteriesteuerung nicht und es sollte auf das andere Template (ohne Netzladung) zurückgestellt werden!

_Um die Entladungsleistung wiederherzustellen, ist eine Umschaltung in den Modus "interne Batteriesteuerung" kurzzeitig, bzw. ein Neustart des Wechselrichters, notwendig._

Für eine Analyse sind die Modbus-Register 1042 (minsoc) und 1028 (relative Ladeleistung) interessant. _Die Schutzfunktion des Wechselrichters erhöht im Winter ggf. dynamisch den Mindestladestand der Hausbatterie, um einen kritischen Ladezustand und häufige Zwangsladung zu vermeiden._

Nach bisherigen Erkentnissen kann auch das KSEM eine erneute Entladung der Batterie unterbinden. Hierbei ist darauf zu achten, dass _keine_ Wechselrichter im KSEM konfiguriert sind. 

`http://KSEM-IP/kostal-solar-electric/app`

![grafik](https://github.com/user-attachments/assets/e99aea19-d9f2-4a04-bbe7-fc1287e6a951)


Im Sinne der wirtschaftlichen, nachhaltigen und sicheren Netzladung sind die Ladungsverluste und Vorgaben zu berücksichtigen!

PS: in der Diskussion #16965 und weiteren lohnt sich das Nachschlagen! 