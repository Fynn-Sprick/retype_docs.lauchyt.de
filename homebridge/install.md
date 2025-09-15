# Homebridge in Docker installieren

Als erstes Docker installieren

[!ref](../docker/docker-install.md)

+++ Docker CLI
```
mkdir /opt/homebridge
docker run -d --net=host --name=homebridge -v /opt/homebridge:/homebridge homebridge/homebridge:latest
```
+++ Docker Compose
Ordner erstellen
```
mkdir /opt/homebridge
```
dann Docker-compose.yml erstellen
```
version: '2'
services:
  homebridge:
    image: homebridge/homebridge:latest
    restart: always
    network_mode: host
    volumes:
      - /opt/homebridge:/homebridge
    logging:
      driver: json-file
      options:
        max-size: '10m'
        max-file: '1'
    healthcheck:
      test: curl --fail localhost:8581 || exit 1
      interval: 60s
      retries: 5
      start_period: 300s
      timeout: 2s
```
dann nach die Docker compose datei starten
```
docker compose up -d
```
+++

dannach kannst du mit der ip und dem port 8581 im web browser auf das webinterface

```
http://<ip of server>:8581
```