1.	Trenne die Wallbox für 10 Sekunden vom Stromnetz. Am besten geht das über die Sicherung. 
2.	Nach dem Neustart öffnet die Wallbox einen WLAN-Hotspot (dieser bleibt nur 15 Minuten aktiv). Dabei ist die SSID die Seriennummer der Wallbox (meist irgendwas mit A22***).
3.	Verbinde dich mit dem WLAN-Hotspot und gib das Passwort `admin123` ein. Bei manchen Boxen bleibt das Passwort auch leer.
4.	Öffne einen Browser und gib in der Adresszeile die IP-Adresse `192.168.4.1` der Wallbox ein. Später erreichst die Box schnell über den Website-Titel „AP Mode“.
5.	Nun gelangst du auf das Interface der Wallbox. Hier ist erstmal alles auf Chinesisch. Einfach auf die Weltkugel klicken und so die Sprache umstellen. 
<img src="https://github.com/user-attachments/assets/3b9f861b-599c-4659-a9a5-5e00b2828353" alt="AC011E-01_setting1" width="400">
 
6.	Nun loggst du dich in die Wallbox ein. Das Passwort ist entweder `SGC666` oder entspricht der Pin auf der Ladekarte. Der könnte so aussehen: AB12
7.	Jetzt gehst du  auf die Netzwerkeinstellungen und trage dort den Namen deines WLANs und dein WLAN-Passwort ein.
8.	Jetzt ist es wichtig den OCPP-Link zum Websocket von evcc einzutragen:  `ws://[evcc-adresse]:8887` (nicht wss://)
9.	Nicht wundern, die Wallbox ergänzt hier automatisch ihre Seriennummer. 

<img src ="https://github.com/user-attachments/assets/5f5cd675-e1d8-4195-b42c-10ddbbbcd26c" alt="AC011E-01_setting1" width="400">

10.	Nun zurück in das Hauptmenü und über „Charger Setup“ Kontrollierst du ob die „Plug&Charge“ Einstellung auf „Network Mode“ (oder bei manchen Boxen auch „OCCP“ genannt) steht.
 
<img src ="https://github.com/user-attachments/assets/8147d9df-d763-4d10-a873-55641e8a579e" alt="AC011E-01_setting1" width="400">

<img src ="https://github.com/user-attachments/assets/c8ae6219-2f14-408e-8508-c4018a6fe0a7" alt="AC011E-01_setting1" width="400">

11.	Über „Confirm“ speicherst du die Einstellungen. 
12.	WICHTIG! Die Wallbox darf nicht über eine Kommunikationsschnittstelle (RS485, USB, ETH) mit dem Wechselrichter verbunden seien. Sonst wird dieser evcc übersteuern und es kommt zu Fehlverhalten. 
13.	Nun zu der Konfiguration in evcc. Hier ist der Link zum OCPP Template: [OCPP 1.6J](https://docs.evcc.io/docs/devices/chargers#ocpp-16j-kompatible-wallbox-mit-smart-charging-profil) 

<pre><code>
chargers:
- name: A22Axxxx
  type: template
  template: ocpp
  remotestart: true
  metervalues: 
  - Current.Offered

loadpoints:
- title: Wallbox
  charger: A22Axxxx
  mode: pv
</code></pre>



Hoffentlich erspart euch die Anleitung etwas Zeit. Viel Erfolg beim Nachbauen. 
A.S.

