# Jellyfin installieren

# Jellyfin mit Docker

Als erstes Docker installieren

[!ref](docker-install.md)

dannach noch ein paar Ordner für Jellyfin erstellen

```
mkdir -p /srv/jellyfin/{config,cache}
```

dann nur noch das Docker image downloaden und starten

```
docker pull jellyfin/jellyfin:latest
docker run -d -v /srv/jellyfin/config:/config -v /srv/jellyfin/cache:/cache -v /media:/media --net=host jellyfin/jellyfin:latest
```

Fertig!

# Jellyfin per APT installieren

Als erstes mal alles auf den neusten Stand bringen

```
apt update && apt upgrade -y
```

dann ein paar Packete installieren die **wichtig** sind

```
apt install curl -y
```

zu letzt nur das **Offizelle** Script von Jellyfin ausführen

```
curl https://repo.jellyfin.org/install-debuntu.sh | sudo bash
```