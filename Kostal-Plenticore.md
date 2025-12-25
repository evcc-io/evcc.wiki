# Netzladung der Hausbatterie


Ein anderes "Kostal Plenticore"-Template übernimmt die Funktionen Batteriesperre und Netzladung, siehe auch:

https://docs.evcc.io/docs/devices/meters#plenticore-hybrid-inkl-netzladung-der-hausbatterie


## Grundsätzliches Funktionsprinzip der Batterieladung
Die Netzladefunktion bei Kostal Wechselrichtern arbeitet nach folgendem Prinzip: 
1. evcc gibt via Modbus einen Prozentwert für die maximale Wirkleistung vor, mit der die Batterie geladen wird. Dies führt zur Ladung der Batterie mit der technisch maximal erlaubten Wirkleistung, abhängig vom Ausbau der Batterie (Anzahl der Einheiten) und Leistung des Wechselrichters. 
2. Nach Beenden der Ladung beschreibt evcc _keine_ Register des Wechselrichters mehr. Ein Watchdog des Wechselrichters führt nach Ablauf dazu, dass die interne Regelung des Wechselrichters wieder übernimmt und eine entsprechende passende Leistung abgegeben wird. 

**Hierbei ist wichtig, dass kein anderes System schreibend auf den Wechselrichter zugreift:**
* Sollte ein anderes System auch in die von evcc beschriebenen Register schreiben, ist keine eindeutige Regelung mehr gegeben und die regelnden Systeme arbeiten ggf. gegeneinander. 
* Bei schreibendem Zugriff auf andere Register der externen Batteriesteuerung wird ggf. auch verhindert, dass die interne Regelung übernimmt. Die Entladeleistung der Batterie würde nicht auf den aktuellen Bedarf geregelt, da die externe Steuerung aktiv bleibt.

## Probleme bei Wechselrichtern älterer Generationen
Leider haben bisherigen Rückmeldungen gezeigt, dass genau dies bei manchen Wechselrichtern älterer Generation nicht funktioniert. Es wird aktuell davon ausgegangen, dass nur der Hersteller Abhilfe schaffen kann. Betroffen sind wenige, aber nicht alle G1 Hybrid-Wechselrichter. Eine genaue Identifizierung war bisher nicht möglich.

Jeder Kunde sollte dazu bei Bedarf den [Herstellersupport](https://www.kostal-solar-electric.com/de/service-support/kontakt/) nutzen und eng mit dem Installateur (Garantie) abstimmen! _Nutzt dann bitte das Stichwort "Modbus Timeout EVCC", aber bitte erst nachdem alle anderen Ursachen ausgeschlossen wurden (Konfigurationsfehler, etc.)!_

Grundsätzlich ist das Template `kostal-plenticore-gen2` für alle Kostal Plenticore Wechselrichter (G1/G2/G3) anwendbar. Anhand der Informationen auf der Webseite des Wechselrichters können die Details abgelesen werden 

`http://wechselrichter-ip/de-de/#/info`:

![image](https://github.com/user-attachments/assets/3eccb127-5e33-4f20-ac10-fd4ba55ad057)

Die Softwareversionen repräsentieren dabei den Wechselrichter-Typ (ohne Gewähr!):
* G1: 01.x 
* G2: 02.x
* G3: 03.x

<!---
Die Umstellung auf die Netzladungsfunktion liegt beim Anwender, und zwar durch die Auswahl des entsprechenden Templates.
--->

Durch die Auswahl des entsprechenden Templates kann die Netzladefunktion verwendet werden, die Ladeleistung ist eine notwendige Angabe (maxchargepower), z.B. 4200. Sie hängt von der Hardwarekonfiguration ab und lässt sich in den Datenblättern oder Register 1038 des Wechselrichters ablesen.

Wird noch das `kostal-plenticore`-Template genutzt, ist nur die Batteriesperre möglich (**keine** Netzladung!). Die Aufspaltung in zwei Templates ist aktuell ein notwendiger Kompromiss. Die Ursachen sind bisher nicht ersichtlich geworden.

In einer UI basierten Batterie-Konfiguration heißt das Template `Plenticore Hybrid, inkl. Netzladung der Hausbatterie` und muss ggf. anstelle des vorherigen Templates eingerichtet werden. Die Einstellung im UI hat Priorität vor der Konfiguration in der `evcc.yaml`. **Hierbei auf Eindeutigkeit achten, eine Batterie sollte auch nur einmal konfiguriert werden!**

## Generelle Voraussetzungen:
1. **Prüfen, ob die externe Modbussteuerung aktiviert ist** (_Handwerkerzugang!_)
2. **Watchdog prüfen** - in der `evcc.yaml` bzw. im UI passend zur Einstellung am Wechselrichter einstellen (z.B. 60s):

`http://wechselrichter-ip/de-de/#/service/battery`

![image](https://github.com/user-attachments/assets/049132d7-9939-48f1-a6c8-b725704b43f5)

3. **das Template für die Netzladung konfigurieren: _kostal-plenticore-gen2_** (siehe Link oben)

4. **bei Bedarf Batteriesperre und die Netzladungsfunktion in evcc aktivieren**
  * Konfiguration - Hausbatterie - "Verhindere Entladung im Schnell-Modus und bei geplantem Laden."

<!--- 5. **seitens evcc wird ein variabler Stromtarif vorausgesetzt** --->
<!--- Das geht doch auch bei CO2? --->


### Nach der Konfiguration
Prüfen, ob:
* die Netzladung (Netzladungskosten setzen; Batteriemodus "charge") oder Batteriesperre (Ladepunkt: aktiv, schnell; Batteriemodus "hold")

![image](https://github.com/user-attachments/assets/aed9b960-04b1-4ada-9ba1-5251578c1256)

* während der Netzladung prüfen, ob aus dem Netz in die Batterie gespeichert wird (nach wenigen Minuten bis zum Maximalwert)

![image](https://github.com/user-attachments/assets/63c22a37-32ba-410f-86b8-784a6ac417d9)

Der Start der Ladung kann etwas Zeit in Anspruch nehmen! 


### Nach der Netzladung
Z.B. nach wenigen Minuten zur Probe (Batteriemodus war "charge"):
* prüfen, ob die Entladungsleistung der Batterie wieder zum benötigten Strombedarf passt und der Netzbezug vermieden wird

![image](https://github.com/user-attachments/assets/854c0052-4381-43d2-8e7b-99f77a38408e)


Nachdem evcc in den Batteriemodus "normal" umgeschaltet hat, verringert sich die Ladeleistung langsam, bis nach wenigen Minuten wieder entladen werden sollte.


## Fehlersuche

**Achtung:** Sollte der Netzbezug nach Batteriesperre oder Netzladung nicht ausgeglichen werden, funktioniert die Umschaltung des Wechselrichters in die interne Batteriesteuerung nicht und es sollte auf das andere Template `kostal-plenticore` (ohne Netzladung) zurückgestellt werden!

_Um die Entladungsleistung wiederherzustellen, ist eine Umschaltung in den Modus "interne Batteriesteuerung" kurzzeitig, bzw. ein Neustart des Wechselrichters, notwendig._

Für eine Analyse sind die Modbus-Register 1042 (minsoc) und 1034/1040 (absolute Ladeleistung/Entladeleistung) interessant. _Die Schutzfunktion des Wechselrichters erhöht im Winter ggf. dynamisch den Mindestladestand der Hausbatterie, um einen kritischen Ladezustand und häufige Zwangsladung zu vermeiden._

<!---
Nach bisherigen Erkentnissen kann auch das KSEM eine erneute Entladung der Batterie unterbinden. Hierbei ist darauf zu achten, dass _keine_ Wechselrichter im KSEM konfiguriert sind. 

`http://KSEM-IP/kostal-solar-electric/app`

![grafik](https://github.com/user-attachments/assets/e99aea19-d9f2-4a04-bbe7-fc1287e6a951)
--->

Die Netzladefunktion lässt sich auch manuell über die Kommandozeile von evcc anstarten. Folgender Befehl lädt die Batterie für 30s: 
`sudo evcc -c /etc/evcc.yaml -l trace meter battery1 -b charge -w 30s`
Die weiteren Batteriemodus können mit `normal` oder `hold` eingestellt werden. 

Inzwischen ist der Batteriemodus auch über die REST-API (oder MQTT) steuerbar, d.h. eine externe Automatisierung kann evcc den Batteriemodus extern vorgeben (siehe [Doku batterymode](https://docs.evcc.io/docs/integrations/rest-api)).

<!--- Im Sinne der wirtschaftlichen, nachhaltigen und sicheren Netzladung sind die Ladungsverluste und Vorgaben zu berücksichtigen! --->

Ab dem Release 0.210.3 bzw. 0.211.2 wird nicht mehr das relative Laderegister 1024 auf 0% (hold) bzw. 100% (charge) gesetzt, sondern die absolute Batterieleistung in Register 1040 oder 1034.In der Konfiguration ist jetzt der maxchargepower Parameter notwendig und sollte auf einen passenden positiven Wert entsprechend möglichen Batterieleistung gesetzt werden. 

**Die Netzladung funktioniert erst wieder, nachdem die nötige Angabe gemacht wurde (breaking change). Bitte die Datenblätter prüfen.** 
Die Werte stehen auch im Register 1038 (max. Ladeleistung).

PS: in der Diskussion [#16965](https://github.com/evcc-io/evcc/discussions/16965) und weiteren lohnt sich das Nachschlagen - und auch die [Lifehacks](https://github.com/evcc-io/evcc/wiki/aaa-Lifehacks) sind einen Blick wert! 