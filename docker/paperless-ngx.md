# Paperless-ngx installieren

Als erstes Docker installieren

[!ref](docker-install.md)

dann gehst du in den /opt Ordner

dort machst du dann ein Ordner der paperless heißt

dann machst du eine datei die docker-compose.yml heißt

und dort packst du folgendes rein

``` docker-compose.yml
version: "3.4"
services:
  broker:
    image: docker.io/library/redis:7
    restart: unless-stopped
    volumes:
      - redisdata:/data
  db:
    image: docker.io/library/postgres:15
    restart: unless-stopped
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      POSTGRES_DB: paperless
      POSTGRES_USER: paperless
      POSTGRES_PASSWORD: paperless
  webserver:
    image: ghcr.io/paperless-ngx/paperless-ngx:latest
    restart: unless-stopped
    depends_on:
      - db
      - broker
    ports:
      - "8010:8000"
    healthcheck:
      test: ["CMD", "curl", "-fs", "-S", "--max-time", "2", "http://localhost:8000"]
      interval: 30s
      timeout: 10s
      retries: 5
    volumes:
      - data:/usr/src/paperless/data
      - media:/usr/src/paperless/media
      - ./export:/usr/src/paperless/export
      - ./consume:/usr/src/paperless/consume
    environment:
      PAPERLESS_REDIS: redis://broker:6379
      PAPERLESS_DBHOST: db
      USERMAP_UID: 1000
      USERMAP_GID: 100
      PAPERLESS_TIME_ZONE: Europe/Berlin
      PAPERLESS_OCR_LANGUAGE: deu
      PAPERLESS_ADMIN_PASSWORD: "admin"
      PAPERLESS_ADMIN_USER: "admin"
volumes:
  data:
  media:
  pgdata:
  redisdata:
```

dann die datei Speichern!

dann noch die docker compose datei starten mit

```
docker compose up -d
```

nach ein zeit kannst du das Webinterface über 

```
http://<Dein IP>:8010
```

erreichen

!!!
Die Default anmeldedaten sind admin/admin
!!!