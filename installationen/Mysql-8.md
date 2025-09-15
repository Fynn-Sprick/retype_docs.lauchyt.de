# MySQL 8 installieren (nur für Debian > 12)

Als erstes mal alles auf den neusten Stand bringen
```
apt update && apt upgrade -y
```
dann ein paar Pakete installieren die **wichtig** sind
```
apt install wget sudo -y
```

# MySQL APT repository Installieren

```
wget https://dev.mysql.com/get/mysql-apt-config_0.8.30-1_all.deb
```
dann
```
sudo apt install ./mysql-apt-config_0.8.30-1_all.deb
```
dann
```
apt update
```

# MySQL 8 Installieren

```
sudo apt install mysql-server
```
dann noch
```
mysql_secure_installation
```

FERTIG!