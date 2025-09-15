# Speedtest Tracker installieren

Als erstes Docker installieren

[!ref](docker-install.md)

# Ordner erstellen

Mache ein Ordner der speedtest-tracker heißt und ambesten in /opt/

Beispiel:
```
mkdir /opt/speedtest-tracker
mkdir /opt/speedtest-tracker/web
```

# Docker Compose File

Gehe in den erstellten speedtest-tracker Ordner

```
cd /opt/speedtest-tracker
```

in dem Ordner erstellst du nun eine docker-compose.yml Datei

```
nano /opt/speedtest-tracker/docker-compose.yml
```

in der docker-compose.yml

fügst du das hier ein:

```

version: '3.3'
services:
    speedtest-tracker:
        container_name: speedtest-tracker
        ports:
            - '8080:80'
            - '8443:443'
        environment:
            - PUID=1000
            - PGID=1000
            - DB_CONNECTION=mysql
            - DB_HOST=db
            - DB_PORT=3306
            - DB_DATABASE=speedtest_tracker
            - DB_USERNAME=speedy
            - DB_PASSWORD=password
        volumes:
            - speedtest-app:/config
            - '/opt/speedtest-tracker/web:/etc/ssl/web'
        image: 'ghcr.io/alexjustesen/speedtest-tracker:latest'
        restart: unless-stopped
        depends_on:
            - db
    db:
        image: mariadb:10
        restart: always
        environment:
            - MARIADB_DATABASE=speedtest_tracker
            - MARIADB_USER=speedy
            - MARIADB_PASSWORD=password
            - MARIADB_RANDOM_ROOT_PASSWORD=true
        volumes:
            - speedtest-db:/var/lib/mysql
volumes:
  speedtest-app:
  speedtest-db:

```

dann startest du die docker compose datei mit 

```
docker compose up -d
```

nach einer kleinen Wartezeit kannst du das Webinterface nun erreichen unter

```
http://DEINE-IP:8080/admin
```

und die standart anmeldedaten sind admin@example.com und password