# Docker Daemon über IP

Öffne oder erstelle die daemon.json
```
sudo nano /etc/docker/daemon.json
```
und füge dort
```
{
    "hosts": ["tcp://0.0.0.0:2375", "unix:///var/run/docker.sock"]
}
```
ein.

Ändere nun den docker.service etwas um
```
sudo nano /lib/systemd/system/docker.service
```
und andere dort die Zeile ExecStart... um
```
ExecStart=/usr/bin/dockerd
```
in das um.

Du musst dann den Systemctl daemon neuladen mit
```
sudo systemctl daemon-reload
```

Dann noch Docker neustarten
```
sudo systemctl restart docker
```