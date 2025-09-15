# Update von Debian 12 auf Debian 13

Erst einmal alles noch einmal aktuallisieren bevor man alles auf Debian 13 anpasst
```
sudo apt update && sudo apt full-upgrade
```
Mit diesem Command ersetzt zu alles von Bookworm (Debian 12) zu Trixie (Debian 13)
```
sed -i 's/bookworm/trixie/g' /etc/apt/sources.list && sed -i 's/bookworm/trixie/g' /etc/apt/sources.list.d/*
```
Dannach machst du
```
sudo apt update
```
dann
```
sudo apt dist-upgrade -y
```
Pass auf du musst zwischendurch Sachen bestätigen!

# Nach dem Update

Du musst noch ein reboot ausführen

```
reboot
```

Nachdem Update musst noch diesen Command ausführen damit die sources.list auf das die neue formatierung angepasst wird
```
sudo apt modernize-sources
```