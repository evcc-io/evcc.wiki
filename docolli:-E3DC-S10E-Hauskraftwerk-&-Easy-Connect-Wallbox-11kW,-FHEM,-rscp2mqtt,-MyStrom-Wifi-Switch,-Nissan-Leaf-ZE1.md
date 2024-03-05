**Gleich vorneweg:** 

Wer ein E3/DC Hauskraftwerk (HKW) und die Easy Connect Wallbox zusammen mit evcc betreiben will, sollte unten in den Bereich "Wallbox" schauen. Dort habe ich beschrieben, wie es inzwischen möglich ist, dass das HKW weiterhin lesend die Werte der Wallbox bekommt, ohne störend in die evcc Steuerung reinzugrätschen. So bekommt man weiterhin die korrekten Werte des reinen Hausverbrauchs (sonst sind die Ladungen der Wallbox mit drin), hat die Statistiken für Haus und Auto getrennt im E3/DC Web-Portal und kann sogar die im HKW selbst verbaute Steuerung, bis zu welchem SOC der Hausbatterie diese die Wallboxladung unterstützt, nutzen.

# SmartHome 
## Der Anfang

Schon vor fast 10 Jahren habe ich mir einen Raspbery Pi besorgt und darauf Raspbian mit [FHEM](https://fhem.de/fhem_DE.html) als Hausautomationssystem installiert. Zunächst hauptsächlich um 
1. Den insgesamten Stromverbrauch per ELV Energiezähler (mit Sensor für die Ferraris-Scheibe !) aufzuzeichnen
2. Einzelne Verbraucher (z.B. Waschmaschine, Trocker) per Zwischenstecker (aktuell MyStrom Wifi Switch) aufzuzeichnen
3. Meine Heizungstemperaturen per 1-wire Sensoren aufzuzeichnen
4. Die Temperaturen von Solarthermie samt Pufferspeicher aufzuzeichnen

Das Logging erfolgte bis vor 3 Jahren von FHEM aus in Dateien auf der SD-Karte, was aber häufiger zu ärgerlichen Defekten der SD-Karte führte.

## Aktueller Stand

Später kamen noch weitere 433 / 866Mhz Funkkomponenten hinzu, die alle per USB-CULs am Raspi hängen.

5. Außen- und Innentemperaturen (dazu nutze ich die günstigen Technoline TX 29-IT bzw. TX 29 DHT-IT)
6. Zisterne- und Heizölstand (Ultraschallsensor FT002)
7. Regensensor (ADE WS1907)
8. mit der PV kam ein neuer Stromzähler mit optischer Schnittstelle, also Umrüstung von (1.) auf Lesekopf mit Tasmota
9. Detektion ob Brenner, Heizungs- bzw. Solarpumpen laufen (über selbst programmierte ESP32 mit Optokopplern)
10. Ablesen der Wasseruhr über einen ESP32 mit Kamera ([AI on the edge](https://github.com/jomjol/AI-on-the-edge-device))

Inzwischen erfolgt das Logging auf eine externe MariaDB Instanz auf einem Synology NAS. Auf diesem läuft auch in einer VM ein Alpine Linux, welches Grafana zur Visualisierung der geloggten Daten hostet.

Später (mit PV-Anlage und E-Auto) kam dann evcc mit auf den Raspi, FHEM wurde um einen MQTT-Broker erweitert und ganz neu ist mit [rscp2mqtt](https://github.com/pvtom/rscp2mqtt) ein Programm dazu gekommen, um mein E3/DC HKW komplett per RSCP auszulesen und steuern zu können. Über Modbus lässt das E3/DC leider nur sehr eingeschränkt zu.

Aktuell habe ich meinem FHEM mit FTUI3 eine schöne Oberfläche verpasst und auch ein Android-Tablett an eine Wand geschraubt, über das man mit dem Fullscreen Kiosk-Browser "[Fully](https://www.fully-kiosk.com/)" auf FHEM (FTUI), evcc und Grafana zugreifen kann.

![grafik](https://github.com/evcc-io/evcc/assets/78646938/ba6f88a9-5918-4652-8df0-6c8258963cf0)

![grafik](https://github.com/evcc-io/evcc/assets/78646938/1b0a1ddc-6264-4c63-8099-777f68eeb9fc)

![grafik](https://github.com/evcc-io/evcc/assets/78646938/ae117cc5-1a32-4a1d-9084-d19c2cbc7290)

# PV-Anlage

Die PV-Anlage mit Batteriespeicher kam 04/2022, nachdem ich in unserer Firma gesehen habe, wie gut das funktioniert und wie wenig Kabel dafür vom Dach kommen muss. Ich habe mich für ein E3/DC System entschieden, weil dieses (im Gegensatz zum alternativ angebotenen Senec-System) eine deutliche höhere Lade- und Entladeleistung (4,5kW) hatte, Notstrom- und Inselfähig ist, wobei ich nicht damit rechne, dass ich das mal wirklich für länger brauche. Die hohe Ladeleistung spielt bei Tagen, in denen die Sonne nur kurz, dafür aber intensiv, scheint (wir haben öfters Nebel am Vormittag) Vorteile, da bekommt man den Speicher in 3h komplett voll. In unserer Firma haben wir Senec Speicher, die laden nur mit max. 2kW und brauchen so fast den ganzen Tag, um voll zu werden.

Ich habe 12,6kWp aufgeteilt auf 2 Dachhälften: 8,1kWp sind auf dem SO-Dach, 4,5kWp sind auf dem NW-Dach. Im Juli ist der Peak auf dem SO-Dach um ~12:00h, auf dem NW-Dach um 16:00h.

![grafik](https://github.com/evcc-io/evcc/assets/78646938/ac449d84-5295-4cb7-a2dc-a231804639b2)

Was aber viel wichtiger ist (und darum sollte man, wenn möglich, auch nicht ideale Dachflächen belegen), ist die Tatsache, dass bei trübem Wetter beide Dachflächen gleich viel relative Leistung erzeugen. Die gesamte PV-Leistung ist bei diesem Wetter also nur von der verlegten Fläche, aber nicht von der Ausrichtung abhängig.

![grafik](https://github.com/evcc-io/evcc/assets/78646938/ecff051f-6126-4c62-80d3-809da93bdbdd)
 
Als E3/DC HKW habe ich das S10E, zunächst mit 3 Batteriemodulen, bald darauf aber komplett ausgerüstet mit 13,1kWh.

![grafik](https://github.com/evcc-io/evcc/assets/78646938/67932130-449a-482d-b776-c0b9fc010021)

Eine Wallbox habe ich mir auch gleich installieren lassen. Damit alles gut zusammenspielt, habe ich mich für die E3/DC Easy Connect entschieden. Seit die Einbindung sowohl in evcc als auch ins E3/DC System klappt ist diese für mich eigentlich ideal gewählt.

# evcc

## Wallbox

Sorry, kommt noch...

## E-Auto

## Config

# Heizung