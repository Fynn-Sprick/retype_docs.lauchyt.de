# Mailcow installieren

Als erstes installierst du Docker.
Hier zu findest du hier die Anleitung:
[!ref](../docker/docker-install.md)

# Mailcow runterladen

Als erstes einmal "git" installieren
```
apt install git -y
```

danach gehst du in den "/opt" Ordner
```
cd /opt
```

in dem "/opt" Ordner lädst du Mailcow runter

```
git clone https://github.com/mailcow/mailcow-dockerized
```

# Mailcow installieren

Zum installieren  gehst du einmal in den Mailcow Ordner rein

```
cd /opt/mailcow-dockerized
```

dort führst du einmal das Skript zur Config generation aus

```
./generate_config.sh
```

# Mailcow das erste mal starten

Zum ersten mal starten gehst du in den Mailcow Ordner

```
cd /opt/mailcow-dockerized
```

dort führst du den Docker compose up command aus

```
docker compose up -d
```

Wenn keine Fehler kommen kannst du Webinterface über die IP des Server im Browser öffnen