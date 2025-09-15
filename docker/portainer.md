# Portainer in Docker installieren

Als erstes Docker installieren

[!ref](docker-install.md)

dann kannst du auch schon Portainer installieren

+++ Buiness Edition
Als erstes ein Docker Volume erstellen
```
docker volume create portainer_data
```

Dann kannst du mit dem Command 
```
docker run -d -p 8000:8000 -p 9443:9443 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ee:latest
```
den Docker starten

+++ Community Edition
Als erstes ein Docker Volume erstellen
```
docker volume create portainer_data
```

Dann kannst du mit dem Command 
```
docker run -d -p 8000:8000 -p 9443:9443 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce:latest
```
den Docker starten
+++

Nach dem starten des Dockers kannst du mit der IP deines Server und den Port 9443 auf Portainer zugreifen

```
https://SERVER IP:9443
```