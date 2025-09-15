# Mailcow und Proxmox Mail Gateway verbinden

!!!danger ACHTUNG
Aktuell noch nicht ganz funktions fähig (Mails senden geht, aber empfangen nicht)!
!!!

Als erstes musst du Mailcow und Proxmox Mail gateway installiert haben, aber auf unterschidlichen Systemen/VMs.
[!ref](Mailcow-install.md)
[!ref](PMG-Install.md)

# Mailcow einrichten

Domain muss bereits mit Mailcow verbunden sein.

!!!
Mit DNS einträgen die Mailcow vorschreibt!
!!!

Du musst dann im Mailcow Admin Interface unter System -> Konfiguration -> Routing das Proxmox Mail Gateway als Senderabhängige Transport Maps eintragen.

![](/mail/Bilder/Mailcow-Transport-Routing.png)

!!!danger
Mit dem Port 26!
!!!

Sobald du das gemacht hast gehst du einmal in die Einstellungen deiner Domain und wählst dort den eben erstellten Senderabhängige Transport Maps aus. Dazu aktivierst du unten bei den Relay-Optionen die Optionen "Diese Domain relayen" und "Alle Empfänger-Adressen relayen".

![](/mail/Bilder/Mailcow-Domain-Settings.png)

# Proxmox Mail Gateway einrichten

Du gehst in das Admin Interface von deinem Proxmox Mail Gateway und dort gehst du zu Configuration -> Mail Proxy. Dort trägst du bei Default Relay die IP deines Mailcow Servers ein zuätzlich aktivierst du die Option "Disable MX lookups"

![](/mail/Bilder/PMG-Relaying.png)

dann gehst du weiter zu "Relay Domains" und dort trägst du die Domains ein die in deinem Mailcow hinterlegt sind.
![](/mail/Bilder/PMG-Domains.png)

Sobald das erledigt ist gehst du weiter zu "Transports" dort sagst du add und gibts deine Domain ein, als Host dein Mailcow Server und du deaktivierst die Option "Use MX" und dann auf Create.
![](/mail/Bilder/PMG-Transports.png)

zu guter letzt gehst du noch auf Netzworks und fügst dein Netzwerk/Netzwerke hinzu.

!!!danger
Solte es bei dir über eine VPN Verbindung gehen trage das Netzwerk von der VPN Verbindung auch ein!
!!!