## Hausinstallation
### PV Anlage
* Kostal Plenticore Plus 7.0 Wechselrichter (für 7,75 kW PV-Modulleistung)
* BYD Battery Box 6.4H (erweitert auf 7,2 kWh Kapazität)
### Energiemeter
* Kostal Energy Manager EM300-LR
### Wallbox
* Hardy Barth cPH1  mit eCB1 zur Steuerung
### eAuto
* Seat Mii electric (36 kWh Akku, 2-phasiges Laden)
* evcc kann den Ladezustand und die geschätzte, verbleibende Reichweite anzeigen. Damit das funktioniert, musste ich mich einmal auf der Seite von Cupra mit meinen Seat Connect Daten anmelden und den Datenschutzbestimmungen und AGBs zustimmen. Seitdem läuft es völlig reibungslos.
### Shelly Pro3EM 
* ich weiss noch nicht genau, wofür ich ihn jetzt benutze - ich hatte ihn eigentlich für eine Steuerung Marke Eigenbau gedacht, nachdem ich mit der Hardy Barth Steuerung nicht zufrieden war und bevor ich evcc gefunden hatte. 
Die Leute bei Hardy Barth haben aber einen sehr guten und hilfsbereiten Kundenservice!

## Usecases
* PV-Überschussladen
* Logging der Ladevorgänge für die Steuer
* Spaß am Strom produzieren (und gutes Gewissen beim selber verbrauchen:-)

## weitere Planung:
Da wir auch die Nachmittags-/Abendsonne nutzen wollen (kommen häufig erst Nachtmittags bzw. Abends von der Arbeit nach Hause) und eine Insellösung wollten, ist derzeit eine Erweiterung in Arbeit. Es sind bereits die Module für weitere 7 kW auf der Westseite des Daches installiert, es fehlt noch der Anschluß. Bestellt ist ein neuer Wechselrichter (Sungrow SH 10 RT für eine Insellösung) sowie ein neuer Akku (Sungrow SB 9,6). Sollte beides auch mit evcc zusammenarbeiten...


### Meine Konfiguration evcc.yaml

```yaml
# open evcc at http://evcc.local:7070
network:
  schema: http
  host: evcc.local # .local suffix announces the hostname on MDNS
  port: 7070

log: debug
levels:
  cache: error

sponsortoken: XXX

# unique installation id
plant: xxxxxxxxxxxxxxxxxxxxxxxxxxxx

interval: 30s # control cycle interval

meters:
- type: template
  template: kostal-plenticore 
  id: 71  
  host: 192.168.XX.XX
  port: 1502  
  usage: pv  
  modbus: tcpip  
  name: pv1
- type: template
  template: kostal-plenticore 
  id: 71  
  host: 192.168.XX.XX  
  port: 1502  
  usage: battery  
  modbus: tcpip  
  name: battery2
- type: template
  template: kostal-ksem-inverter 
  id: 71  
  host: 192.168.XX.XX
  port: 1502  
  usage: grid  
  modbus: tcpip  
  name: grid3
- type: template
  name: Shelly3P
  template: shelly-pro-3em
  usage: grid
  host: 192.168.XX.XX
  user:
  password: xxxxxxxxxx

chargers:
- name: Hardy_Barth
  type: template
  template: hardybarth-ecb1
  host: 192.168.XX.XX

vehicles:
- type: template
  template: seat 
  title: Seat Mii electric  
  user: username@domain.de
  password: xxxxxxxxxxx
  capacity: 36.8  
  phases: 2
  mode: pv
  name: ev5

loadpoints:
- title: Einfahrt
  enable:    # einschalten, wenn 1 Minute lang mindestens 2000 W Überschuss vorhanden ist
      delay: 1m
      threshold: -2000
  disable:   # ausschalten, wenn 5 Minuten lang mehr als 500 W aus dem Netz bezogen werden
      delay: 5m
      threshold: 500
  charger: Hardy_Barth
  vehicle: ev5
  mode: pv

tariffs:
  currency: EUR # (default EUR)
  grid:
    # static grid price
    type: fixed
    price: 0.363 # [currency]/kWh

  feedin:
    # rate for feeding excess (pv) energy to the grid
    type: fixed
    price: 0.114 # [currency]/kWh

  co2:
    type: grünstromindex
    zip: 76189

site:
  title: Einfahrt
  meters:
    grid: grid3
    pv:
    - pv1
    battery:
    - battery2
```