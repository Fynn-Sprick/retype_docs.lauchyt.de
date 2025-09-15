# Jellyfin auf Debian installieren

Als erstes mal alles auf den neusten Stand bringen
```
apt update && apt upgrade -y
```
dann ein paar Pakete installieren die **wichtig** sind
```
apt install curl gnupg sudo -y
```

# Automatisches Skript zum installieren

Du kannst einfach diesen Command einfügen und dann installiert sich alles von selbst

```
curl https://repo.jellyfin.org/install-debuntu.sh | sudo bash
```

# Manuelle installation

Als erstes musst du noch die Repositorys universe aktivieren 

```
sudo add-apt-repository universe
```

noch eben die GPG Keys hinzufügen

```
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://repo.jellyfin.org/jellyfin_team.gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/jellyfin.gpg
```

noch die Repository von Jellyfin hinzufügen

```
export VERSION_OS="$( awk -F'=' '/^ID=/{ print $NF }' /etc/os-release )"
export VERSION_CODENAME="$( awk -F'=' '/^VERSION_CODENAME=/{ print $NF }' /etc/os-release )"
export DPKG_ARCHITECTURE="$( dpkg --print-architecture )"
cat <<EOF | sudo tee /etc/apt/sources.list.d/jellyfin.sources
Types: deb
URIs: https://repo.jellyfin.org/${VERSION_OS}
Suites: ${VERSION_CODENAME}
Components: main
Architectures: ${DPKG_ARCHITECTURE}
Signed-By: /etc/apt/keyrings/jellyfin.gpg
EOF
```

einmal die Repositorys updaten

```
sudo apt update
```

dann zum schluss noch jellyfin einmal installieren

```
sudo apt install jellyfin
```

# Fertig

Nach dem Starten von Jellyfin kannst du in dein Webrowser gehen und dort auf diese seite

```
http://deine_server_ip:8096/
```

dort müsste es so aussehen

![](/images/Jellyfin.png)

und nun kannst du dein Jellyfin normal einrichten