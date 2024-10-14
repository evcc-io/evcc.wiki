In diesem Beitrag möchte ich grob erklären, wie ich es geschafft habe mein Auto mittels des Überschusses aus einer Energiegemeinschaft zu laden. Es gibt mehrere Wege dies zu tun. Manche werden wohl technisch ausgereifter sein. Ich hab mir halt mit Freund Google und Hilfe aus dem Forum das zusammen gebastelt.
Auch möchte ich hier nicht erklären wie eine [Energiegemeinschaft](https://energiegemeinschaften.gv.at) gegründet wird. Eines sei aber noch erwähnt: Es gibt unterschiedliche Methoden der Stromaufteilung (dynamisch und statisch). Ich habe in meinem Fall eine statische Methode und hier auch den einfachsten Fall, mit einem Erzeuger und einem Teilnehmer.

# Die Hardware:
* Die PV Anlage hat einen Huawei SUN2000 Wechselrichter mit WLAN Dongle
* Ich benutze einen go-e Charger Gemini
* Der Abnehmer hat einen Smart Meter vom Netzbetreiber, ich habe aber einen Shelly Pro3EM zusätzlich installiert
* evcc läuft auf einem Raspberry Pi 5 in einem Docker Container
* Beim Erzeuger habe ich einen Raspberry Pi 4 (für VPN und dynamischen DNS).

# Das Netzwerk:
Im Normalfall hat man alle für evcc notwendigen Komponenten im Haus bzw. im Netzwerk. Dies ist bei einer Energiegemeinschaft nicht der Fall. Darum muss man irgendwie dafür sorgen, dass das lokale evcc diese Daten bekommt. Ich habe das mittels VPN gelöst.
Das schaut dann vereinfacht so aus:

Die VPN-Verbindung stelle ich mittels [WireGuard](https://www.wireguard.com/) her. Daher brauche ich beim Erzeuger auch einen Raspberry Pi.
Damit beide Raspberry Pi mit einem Namen erreichbar sind verwende ich [Duck DNS](https://www.duckdns.org).

# Die virtuelle PV-Anlage:
Das der Abnehmer keine PV-Anlage hat, muss man sich diese zusammenbauen.
Das geht relativ einfach:

`Import/Export Erzeuger * -1 = Import/Export Abnehmer`

Das schaut dann so aus:
`meters:
- name: virtual_PV
  type: custom
  power:
    source: modbus
    id: 1
    uri: 192.168.3.12:502
    timeout: 15s
    connectdelay: 1s
    register:
      address: 37113 # Grid import export power
      type: holding
      decode: int32nan
    scale: 1 #im Template ist -1, das wurde auf +1 geändert
`




