# Batteriesteuerung des Kostal Plenticore (Sperre, Netzladung, Ladesperre)

Das Template `kostal-plenticore-gen2` übernimmt für die Kostal-Plenticore-Wechselrichter die aktive Batteriesteuerung: **Entladesperre**, **Netzladung** und **Ladesperre**. Siehe auch:

https://docs.evcc.io/docs/devices/meters#kostal-plenticore


## Ein Template für alle Plenticore (Zusammenlegung, [PR#30854](https://github.com/evcc-io/evcc/pull/30854))
Früher gab es **zwei** Kostal-Plenticore-Templates: ein einfaches (`kostal-plenticore`), das nur die Batteriesperre über `limitSoc` konnte, und ein zweites (`kostal-plenticore-gen2`) mit zusätzlicher Netzladung. 

Beide Steuerarten sind laut Kostal-Spezifikation für **alle** Generationen (G1/G2/G3) unterstützt. Deshalb wurde zugunsten der Einfachheit auf **ein einziges Template** zusammengelegt: `kostal-plenticore-gen2` deckt jetzt beide bisherigen Bezeichnungen (`kostal-plenticore` und `kostal-plenticore-hw0200`) über `covers` mit ab, das alte Template wurde entfernt. In der UI-basierten Batterie-Konfiguration heißt es schlicht `Plenticore Hybrid`.

**Was das für bestehende Konfigurationen bedeutet:**
* Die Parameter beider Templates sind identisch – bestehende `kostal-plenticore`-Konfigurationen werden auf `kostal-plenticore-gen2` aufgelöst.
* Die Batteriesteuerung erfolgt dabei nun über den generationsübergreifenden `batteryMode` (absolute Register, siehe unten) statt über die frühere `limitSoc`-Implementierung.

Ein bewusster Kompromiss dieser Vereinheitlichung: Für die wenigen älteren Wechselrichter, die die Modbus-Register nicht zuverlässig zurücksetzen (siehe [unten](#probleme-bei-wechselrichtern-älterer-generationen)), gibt es keinen per UI umschaltbaren Rückfall auf das alte Template mehr. Diese Einzelfälle müssen über den Installateur bzw. Kostal-Support gelöst werden.

## Grundsätzliches Funktionsprinzip der Batteriesteuerung
Die Batteriesteuerung bei Kostal-Wechselrichtern arbeitet nach folgendem Prinzip:
1. evcc gibt via Modbus je nach Batteriemodus einen absoluten Leistungswert vor (Lade-Sollwert bzw. Lade-/Entlade-Grenze), mit dem die Batterie geladen bzw. gesperrt wird. Bei der Netzladung führt dies zur Ladung mit der vorgegebenen Wirkleistung, abhängig vom Ausbau der Batterie (Anzahl der Einheiten) und der Leistung des Wechselrichters.
2. Nach Beenden der Ansteuerung (Modus `normal`) beschreibt evcc _keine_ steuernden Register des Wechselrichters mehr. Ein Watchdog des Wechselrichters führt nach Ablauf dazu, dass die interne Regelung des Wechselrichters wieder übernimmt und eine entsprechend passende Leistung abgegeben wird.

**Hierbei ist wichtig, dass kein anderes System schreibend auf den Wechselrichter zugreift:**
* Sollte ein anderes System auch in die von evcc beschriebenen Register schreiben, ist keine eindeutige Regelung mehr gegeben und die regelnden Systeme arbeiten ggf. gegeneinander.
* Bei schreibendem Zugriff auf andere Register der externen Batteriesteuerung wird ggf. auch verhindert, dass die interne Regelung übernimmt. Die Entladeleistung der Batterie würde nicht auf den aktuellen Bedarf geregelt, da die externe Steuerung aktiv bleibt.


## Batteriemodi und verwendete Register
evcc steuert den Wechselrichter über vier Batteriemodi. Die zugehörigen absoluten Register (in W) werden über das Watchdog-Plugin regelmäßig neu geschrieben (Re-Write bei `timeout/2`), damit die Vorgabe erhalten bleibt:

| Modus | Bedeutung | Register | geschriebener Wert |
|-------|-----------|----------|--------------------|
| `normal` | interne Regelung des Wechselrichters (Eigenverbrauch) | 1034 (Lade-Sollwert, absolut) | 0 (einmalig, danach übernimmt der Watchdog des WR) |
| `hold` | **Entladesperre** – Batterie halten, PV-Laden bleibt erlaubt | 1040 (max. Entladeleistung) | 0 |
| `charge` | **Netzladung** – erzwungenes Laden aus dem Netz | 1034 (Lade-Sollwert, absolut) | −`maxchargepower` (negativ = Laden) |
| `holdcharge` | **Ladesperre** – Laden verhindern, Entladung bleibt erlaubt ([PR#30853](https://github.com/evcc-io/evcc/pull/30853)) | 1038 (max. Ladeleistung) | 0 |

Hinweise:
* `hold` und `holdcharge` wirken auf gegensätzliche Achsen: `hold` sperrt die **Entladung** (Reg. 1040 = 0, PV-Laden weiter möglich), `holdcharge` sperrt das **Laden** (Reg. 1038 = 0, Entladung weiter möglich).
* Für den Modus `charge` ist der Parameter `maxchargepower` **zwingend erforderlich** (siehe unten). Ohne diesen Wert liefert das Template `ErrNotAvailable`.
* Die Kostal-Limitregister (z.B. 1038/1040) **persistieren nicht**. Sie werden nur durch das kontinuierliche Re-Writing von evcc am Leben gehalten. Wechselt evcc auf `normal`, stoppt das Re-Writing, und der Wechselrichter fällt nach seinem eigenen Watchdog-Timeout (60s) wieder auf die Werkseinstellung (selbstregelnd) zurück – die Sperre wird also verzögert von selbst aufgehoben. Es ist entscheidend, dass der Watchdog in der Konfiguration von evcc und der des Wechselrichters identisch konfiguriert sind; dabei sind 60s der gemeinsame Standard.


## Probleme bei Wechselrichtern älterer Generationen
Bisherige Rückmeldungen haben gezeigt, dass die Rückgabe an die interne Regelung bei manchen Wechselrichtern älterer Generation nicht zuverlässig funktioniert. Es wird aktuell davon ausgegangen, dass nur der Hersteller Abhilfe schaffen kann. Betroffen sind wenige, aber nicht alle G1-Hybrid-Wechselrichter.

Jeder Kunde sollte dazu bei Bedarf den [Herstellersupport](https://www.kostal-solar-electric.com/de/service-support/kontakt/) nutzen und eng mit dem Installateur (Garantie) abstimmen! _Nutzt dann bitte das Stichwort "Modbus Timeout EVCC", aber bitte erst nachdem alle anderen Ursachen ausgeschlossen wurden (Konfigurationsfehler, etc.)!_

Grundsätzlich ist das Template `kostal-plenticore-gen2` für alle Kostal-Plenticore-Wechselrichter (G1/G2/G3) anwendbar. Anhand der Informationen auf der Webseite des Wechselrichters können die Details abgelesen werden

`http://wechselrichter-ip/de-de/#/info`:

![image](https://github.com/user-attachments/assets/3eccb127-5e33-4f20-ac10-fd4ba55ad057)

Die Softwareversionen repräsentieren dabei den Wechselrichter-Typ (ohne Gewähr!):
* G1: 01.x
* G2: 02.x
* G3: 03.x


## Der Parameter `maxchargepower`
Die Ladeleistung für die Netzladung ist eine notwendige Angabe (`maxchargepower`), z.B. 4200. Sie hängt von der Hardwarekonfiguration ab und lässt sich in den Datenblättern oder in **Register 1038** (max. Ladeleistung) des Wechselrichters ablesen. In der UI werden hierfür auch Vorschlagswerte dargestellt.

In einer UI-basierten Batterie-Konfiguration heißt das Template `Plenticore Hybrid`. Die Einstellung im UI hat Priorität vor der Konfiguration in der `evcc.yaml`. **Hierbei auf Eindeutigkeit achten – eine Batterie sollte auch nur einmal konfiguriert werden!**


## Generelle Voraussetzungen:
1. **Prüfen, ob die externe Modbussteuerung aktiviert ist** (_Handwerkerzugang!_)
2. **Watchdog prüfen** – in der `evcc.yaml` bzw. im UI passend zur Einstellung am Wechselrichter einstellen (z.B. 60s):

`http://wechselrichter-ip/de-de/#/service/battery`

![image](https://github.com/user-attachments/assets/049132d7-9939-48f1-a6c8-b725704b43f5)

3. **das Template `kostal-plenticore-gen2` konfigurieren** (bzw. in der UI `Plenticore Hybrid` auswählen) und `maxchargepower` angeben (siehe oben)

4. **bei Bedarf Batteriesperre und Netzladung in evcc aktivieren**
  * Konfiguration - Hausbatterie - "Verhindere Entladung im Schnell-Modus und bei geplantem Laden."

<!--- 5. **seitens evcc wird ein variabler Stromtarif vorausgesetzt** --->
<!--- Das geht doch auch bei CO2? --->


### Nach der Konfiguration
Prüfen, ob:
* die Netzladung (Netzladungskosten setzen; Batteriemodus "charge") oder Batteriesperre (Ladepunkt: aktiv, schnell; Batteriemodus "hold") greift

![image](https://github.com/user-attachments/assets/aed9b960-04b1-4ada-9ba1-5251578c1256)

* während der Netzladung prüfen, ob aus dem Netz in die Batterie gespeichert wird (nach wenigen Minuten bis zum Maximalwert)

![image](https://github.com/user-attachments/assets/63c22a37-32ba-410f-86b8-784a6ac417d9)

Der Start der Ladung kann etwas Zeit in Anspruch nehmen!


### Nach der Netzladung
Z.B. nach wenigen Minuten zur Probe (Batteriemodus war "charge"):
* prüfen, ob die Entladungsleistung der Batterie wieder zum benötigten Strombedarf passt und der Netzbezug vermieden wird


![image](https://github.com/user-attachments/assets/854c0052-4381-43d2-8e7b-99f77a38408e)

Nachdem evcc in den Batteriemodus "normal" umgeschaltet hat, verringert sich die Ladeleistung langsam, bis nach wenigen Minuten die Entladung wieder startet.


## Batteriemodus manuell setzen (CLI / REST-API / MQTT)
Der Batteriemodus lässt sich zum Testen auch manuell setzen. Über die Kommandozeile lädt folgender Befehl die Batterie für 30s aus dem Netz:

`sudo evcc -c /etc/evcc.yaml -l trace meter battery1 -b charge -w 30s`

Für `-b` sind die Werte `normal`, `hold`, `charge` und `holdcharge` zulässig.

Der Batteriemodus ist außerdem über die REST-API (oder MQTT) steuerbar, d.h. eine externe Automatisierung kann evcc den Batteriemodus extern vorgeben (siehe [Doku batterymode](https://docs.evcc.io/docs/integrations/rest-api)).


## Fehlersuche

**Achtung:** Sollte der Netzbezug nach Batteriesperre oder Netzladung nicht ausgeglichen werden, funktioniert die Umschaltung des Wechselrichters in die interne Batteriesteuerung nicht.

_Um die Entladungsleistung wiederherzustellen, ist eine kurzzeitige Umschaltung in den Modus "interne Batteriesteuerung" bzw. ein Neustart des Wechselrichters notwendig._

Für eine Analyse sind die Modbus-Register 1042 (minsoc) bzw. 1034/1038/1040 (absolute Lade-/Entladeleistung und -grenzen) interessant. _Die Schutzfunktion des Wechselrichters erhöht im Winter ggf. dynamisch den Mindestladestand der Hausbatterie, um einen kritischen Ladezustand und häufige Zwangsladung zu vermeiden._

## Feed-in Curtailment (SunSpec Modell 123)

[#feed-in-curtailment-sunspec-modell-123](#feed-in-curtailment-sunspec-modell-123)

Neben der Batteriesteuerung unterstützt evcc seit [PR#31487](https://github.com/evcc-io/evcc/pull/31487) auch die **Wirkleistungsbegrenzung (Curtailment)** des Kostal Plenticore über **SunSpec-Modell 123 (Immediate Controls)**.

### Firmware-Voraussetzung (G1)

Laut KOSTAL-Interface-Dokumentation ("MODBUS (TCP) & SunSpec – with control information") ist Modell 123 bereits seit einer älteren Dokumentrevision (Stand 09/2020, "valid from firmware 1.44") gelistet. In der Praxis bestätigt:

- Feed-in-Curtailment-Unterstützung vmtl. *nach* **UI 01.18.05255** (2021-02) für G1 – frühere Versionen sind nicht unterstützt.
- Ein problematischer Fall (siehe [Discussion #32122](https://github.com/evcc-io/evcc/discussions/32122#discussioncomment-17771160)) zeigte die Fehlermeldung `curtail: sunspec model not found: [{123 0 WMaxLimPct}]` bei einer sehr alten Firmware; nach Update auf **UI 01.30.12092** behoben.

**Workaround** bei fehlendem Modell 123: Template `sunspec-hybrid` (ohne Curtail-Funktion) statt `kostal-plenticore` als PV Zähler/Meter verwenden.


## Historie / Changelog
* **[PR#31487](https://github.com/evcc-io/evcc/pull/31487):** Kostal-Plenticore-spezifische Ergänzung – Curtailment über SunSpec-Modell

* **[PR#30854](https://github.com/evcc-io/evcc/pull/30854) (Breaking Change):** Zusammenlegung der beiden bisherigen Templates. Das separate, ältere `kostal-plenticore` (nur Sperre über `limitSoc`) wurde entfernt; `kostal-plenticore-gen2` ist jetzt das einzige Template, deckt die bisherigen Bezeichnungen mit ab und steuert über den generationsübergreifenden `batteryMode` statt `limitSoc`.
* **[PR#30853](https://github.com/evcc-io/evcc/pull/30853):** Neuer Batteriemodus `holdcharge` (Ladesperre, Register 1038 = 0).
* **Release 0.210.3 bzw. 0.211.2: (Breaking Change)** Es wird nicht mehr das relative Laderegister 1024 auf 0% (hold) bzw. 100% (charge) gesetzt, sondern die absolute Batterieleistung in Register 1034 (charge) bzw. die Entladeleistung in Register 1040 (hold). Seitdem ist der Parameter `maxchargepower` notwendig und sollte auf einen passenden positiven Wert entsprechend der möglichen Batterieleistung gesetzt werden (siehe Vorschlagsliste optionaler Parameter). **Die Netzladung funktioniert erst wieder, nachdem diese Angabe gemacht wurde. Bitte die Datenblätter prüfen bzw. die Vorschlagswerte bei der Konfiguration nutzen.** Die Werte stehen auch in Register 1038 (max. Ladeleistung).
* **[PR#26972](https://github.com/evcc-io/evcc/pull/26972):** Damit der Wechsel der Batteriemodi mit dem Plenticore zwischen "normal", "charge", "hold" und "holdcharge" erfolgreich ist, entsteht bei Bedarf ein entsprechender Übergangszeitraum der Umschaltung (defer).

PS: In der Diskussion [#16965](https://github.com/evcc-io/evcc/discussions/16965) und weiteren lohnt sich das Nachschlagen – und auch die [Lifehacks](https://github.com/evcc-io/evcc/wiki/aaa-Lifehacks) sind einen Blick wert!
