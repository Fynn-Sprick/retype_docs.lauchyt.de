# Plex installieren auf Debian

Als erstes mal alles auf den neusten Stand bringen
```
apt update && apt upgrade -y
```
dann ein paar Pakete installieren die **wichtig** sind
```
apt install unzip sudo socat libexpat1 apt-transport-https wget software-properties-common -y
```

# Plex Repository adden

Plex Repo key downloaden und hinzufügen

```
curl https://downloads.plex.tv/plex-keys/PlexSign.key | sudo apt-key add -
```

dann noch die Repo adden

```
echo deb https://downloads.plex.tv/repo/deb public main | sudo tee /etc/apt/sources.list.d/plexmediaserver.list
```

dann eben noch die alle Repos updaten
```
sudo apt update
```

# Plex installieren & aktivieren

nur noch Plex installieren

```
sudo apt install plexmediaserver -y
```

und aktivieren

```
sudo systemctl start plexmediaserver && sudo systemctl enable plexmediaserver
```

# Plex einrichten

Wenn du möchtest kannst du einmal gucken ob Plex leuft. 
Das machst du mit diesem Command:

```
sudo systemctl status plexmediaserver
```

Den rest machst du über das Webpanel.

Dieses öffnest du mit dieser URL

```
http://server_ip:32400/web/
```

Dann müsste es so aussehen

![](/images/Plex.png)