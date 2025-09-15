# Docker und Docker Compose installieren

Als erstes mal alles auf den neusten Stand bringen
```
apt update && apt upgrade -y
```
dann ein paar Pakete installieren die **wichtig** sind
```
apt install sudo curl ca-certificates gnupg -y
```

# GPG Key für Docker hinzufügen

```
sudo mkdir -m 0755 -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

# Docker-Repository hinzufügen

Du musst nun die Docker-Repository hinzufügen
```
echo "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
Dann einmal die Repositorys aktuallieren
```
apt update
```

# Docker und Docker Compose installieren

Installiere nun Docker mit diesem Command
```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```
Nachdem du Docker installiert hast kannst du prüfen ob der Docker Dienst leuft
```
docker run hello-world
```
Verifizieren ob Docker Compose auch funktioniert
```
docker compose version
```