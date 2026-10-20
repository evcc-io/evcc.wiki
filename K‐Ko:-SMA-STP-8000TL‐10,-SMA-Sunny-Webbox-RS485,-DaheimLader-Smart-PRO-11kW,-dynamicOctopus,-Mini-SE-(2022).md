# Struktur

Kommunikation

<img height="400" alt="image" src="https://github.com/user-attachments/assets/9044f8e7-82a4-4a15-b950-ce46044bf3aa" />

- [SMA STP 8000TL-10](https://files.sma.de/downloads/STPTL-10-BG-RM-ES-de-11.pdf)
- [SMA Sunny Webbox RS485](https://files.sma.de/downloads/SWebBox-BA-de-36.pdf),
- [DaheimLader Smart PRO 11 kW](https://www.daheimladen.de/daheimlader-smart),
- [dynamicOctopus](https://share.octopusenergy.de/wind-stone-151),

Außerdem ist eine [SMA Power Reduce Box](https://www.sma.de/partner/expertenwissen/einspeise-und-netzsicherheitsmanagement) installiert, da weitere Anlagen vorhanden sind (in Summe über 10 kWp), damit war 2011/2012 ein RSE Pflicht.

# Synology NAS

Alle hier benötigten Software-Instanzen laufen in Docker Containern auf einer Synology NAS (im Container-Manager):

- evcc
- optional: Mosquitto MQTT, InfluxDB & Grafana

## evcc

In evcc wird ein zusätzlicher Pfad nach `/root/bin` eingebunden, in dem Shell-Skripte liegen, die von evcc per Konfig angesprochen werden.

Es wird explizit **keine** Grundlast in evcc konfiguriert, da dies die internen evcc-Berechnungen in Kombination mit dem virtuellen Netz-Zähler irgendwie durcheinanderbringt.

Regelverhalten steht auf 10 s und ist stabil.

Bei Fragen zu den verwendeten Skripten oder Docker-Compose-Dateien gerne melden.

### PV-Leistung

Da der Wechselrichter und die Webbox von 2012 sind, wird die PV-Leistung mittels eines Skriptes direkt per RPC aus der Webbox gelesen.

[SUNNY WEBBOX RPC](https://files.sma.de/downloads/SWebBoxRPC-BA-de-14.pdf)

Definiert per UI als benutzerdefiniertes Gerät, Type script

### Virtueller Netz-Zähler

Die Installation befindet sich auf einem Carport mit Werkstatt, wo nicht wirklich variabler Stromverbrauch vorliegt.

Deshalb wird der Netzzähler simuliert, mit einer geschätzten Grundlast.

Dazu werden

- die PV-Leistung aus der Webbox
- die aktuelle Ladeleistung der Wallbox aus evcc
- die Grundlast per Script-Parameter

miteinander verrechnet.

Definiert per UI als benutzerdefiniertes Gerät, Type script

# DaheimLader Smart PRO

Lt. Anleitung eingestellt auf externe Steuerung (durch evcc).

<img height="360" alt="image" src="https://github.com/user-attachments/assets/e100c511-71de-4874-b3c7-a26191bd635b" />
