# Proxmox Mail Gateway installieren

Als erstes lädst du die ISO runter und bootest davon
[!ref text="Proxmox Mail Gateway ISO Download"](https://proxmox.com/en/downloads/proxmox-mail-gateway/iso)

Sobald du von der ISO gebootet hast gehst du auf "Install Proxmox Mail Gateway (Graphical).

Dann akzeptierst du noch die EULA.

Dannnach kommst du zur Festplatten auswahl dort wählst du deine Festplatte aus und klickst auf weiter.
![](/mail/Bilder/PMG-Festplatte.png)

Dann kommst du zur Sprache/Land auswahl dort Wählst du Sprache, Land usw. aus.
![](/mailcow/Bilder/PMG-Sprache.png)

Dann kommst du zur Admin Account erstellung. Dort gibst du ein Passwort an und eine E-Mail.
![](/mail/Bilder/PMG-Admin-Login.png)

Als letztes kommt dann die Netzwerk Konfiguration. Dort gibst du pmg.DEINE.DOMAIN

!!!danger
Es draf keine interne Domain sein!
!!!

dann nur noch IP-Adresse, Gateway und DNS.
![](/mail/Bilder/PMG-Netzwerk.png)

und dann nur noch next und next drücken.

Es wird ein neustart automatisch ausgeführt.

# Proxmox Mail Gateway erster Start

Sobald dein Mail Gateway gestartet ist kannst du es über https://IP.Adresse.des.Servers:8007
![](/mail/Bilder/PMG-First-Start.png)