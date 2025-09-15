# Wake on Lan und Shutdown über Homebridge

# Homebridge installieren

[!ref](install.md)

# Wake on Lan aktivieren

- Öffne deinen Gerätemanager
- Suche deinen Netzwerkkarte
- Doppelklick auf deinen Netzwerkadapter
- Reiter “Erweitert” öffnen
- Folgende eigenschaften auf “Enabled” stellen:
- - Wake on Pattern Match
- - Wake on Magic Packet
- - SWOI
- Danach oben im Reiter “Energieverwaltung”, alle 3 Haken setzten.

![](../images/netzwerkkarte-wol-aktivieren-windows-10.jpg)

# Firewall Regeln anpassen

- Regeltyp: Benutzerdefiniert
- Programm: Alle Programme
- Protokolle und Ports: Alle
- Bereich:
- - lokale IP-Adressen = Beliebige IP-Adresse
- - Remote Adressen = Diese IP-Adressen -> Hinzufügen -> IP-Adresse deiner Homebirdge (des Raspberry Pi)
- - Aktion: Verbindung zulassen
- Profil: Alle 3 Haken rein oder den Netzwerktyp deines Heimnetzwerks auswählen
- Name: Von Homebridge alles erlauben

# Registrierungs eintrag hinzufügen

Öffne den Registrierungs-Editor und gehe in den Pfad 
```
Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System
```
dort machst du ein neuen Eintrag mit DWORD-Wert (32 Bit) und den bennenst du
```
LocalAccountTokenFilterPolicy
```
und den Wert setzt du auf 1.

![](../images/registry-enable-local-token-filter-policy-for-shutdown.jpg)

# Homebridge Plugin hinzufügen

Du musst das Plugin "Homebridge WOL" installieren

![](../images/homebridge-wol-plugin-fuer-homekit.jpg)

# Zusätzliche Sachen installieren

Du musst noch das Package samba-common installieren!

```
apt install samba-common -y
```

# Homebridge Config ändern 

füge in der Config volgendes ein:

```
"accessories": [
    {
        "accessory": "NetworkDevice",
        "name": "Simons Computer",
        "mac": "DEINE MAC",
        "ip": "IP",
        "pingInterval": 45,
        "wakeGraceTime": 30,
        "shutdownGraceTime": 45,
        "shutdownCommand": "net rpc shutdown --ipaddress IP --user BENUTZERNAME%KENNWORT"
    }
],
```

Du kannst den Namen noch ändern wenn du möchtest.

Du musst die MAC Adresse deines PCs einfügen bei DEINE MAC einfügen

!!!
Ohne Doppelpunkte oder Bindestriche
!!!

Dann musst du noch die IP Adresse deines PCs eintragen überall dort wo IP adresse steht!

Führe auf deinem PC in der CMD einmal whoami aus und das was du als antwort bekommst fügst du bei BENUTZERNAME ein

!!!
Du musst aber das Backslash gehen ein normales Slash tauschen
!!!

Bei KENNWORT musst du dein Kennwort eintragen. Nicht deinen Windows-Hello Pin!

Zu guter letzt musst du noch in die Windows einstellungen gehen und dort eine Einstellung aus machen.

Die du unter Konto -> Anmeldeoptionen findest. Die Option lautet "Für Microsoft-Konten auf diesem Gerät aus Sicherheitsgründen nur Anmeldung mit Windows Hello erlauben". Diese Option machst du Deaktivieren.