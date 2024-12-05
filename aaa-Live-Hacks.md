# Gelegentlich lassen sich individuelle Wünsche/Umstände nur durch "trickreiche Basteleien" erfüllen. Hier möchte ich derartige Lösungen dokumentieren.

## Charger für einen Shelly mit mehreren Kontakten, die gleichzeitig geschaltet werden

Das Beispiel gilt für einen Gen1 Shelly. Die Api Aufrufen müssen bei neueren Shelly enstsprechend angepasst werden.
```
go:
- vm: shelly
  script: |
    import "fmt"
    var relay string

chargers:
- name: test
  type: switchsocket
  enabled: 
    source: http
    uri: http://192.168.178.28/status
    jq: if .relays[0].ison == true then 1 else 0 end
  enable:
    source: go
    vm: shelly
    script: |
      if enable {
        relay = "on"
      } else {
        relay = "off"
      } 
      relay
    out:    
    - name: relay
      type: string
      config:
        source: http
        uri: http://192.168.178.28/relay/0?turn={{ .relay }}
    - name: relay
      type: string
      config:
        source: http
        uri: http://192.168.178.28/relay/1?turn={{ .relay }}
    - name: relay
      type: string
      config:
        source: http
        uri: http://192.168.178.28/relay/2?turn={{ .relay }}
  power:
    source: http
    uri: http://192.168.178.28/status 
    jq: .total_power
  features:
    - integrateddevice
    - heating
  standbypower: 50
```
## Entladung eines steuerbaren Hausspeicher bis zu einem bestimmen Preis sperren

Wenn man nicht möchte, dass der Hausspeicher bei günstigem Netzstrom entladen wird, um die Energie für einen teureren Zeitraum zu behalten, kann man das mit einem Fake-Loadpoint erreichen.
Bei diesem Loadpoint stellt man im Modus "PV" die gewünschte Preisgrenze ein. Wenn diese unterschritten wird, wird der Hausspeicher gesperrt. 

Ebenso kann der Hausspeicher dadurch auch manuell gesperrt werden, wenn man den Modus "schnell" auswählt.

```
chargers:
- name: bat_sperre
  type: template
  template: demo-charger
  status: C
  enabled: true

loadpoints:
- title: Bat_Sperre
  charger: bat_sperre
  mode: pv
```