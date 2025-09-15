# Nextcloud auf Debian

Als erstes musst die diese Sachen installieren!

[!ref](php8.0.md)
[!ref](mariadb.md)

```
apt install apache2
```

und wenn du möchtest kannst du auch phpmyadmin installieren

[!ref](phpmyadmin.md)

# PHP Addons installieren

+++ Php8.1
```
apt install php8.1 -y
apt install php8.1-ctype -y
apt install php8.1-curl -y
apt install php8.1-dom -y
apt install php8.1-fileinfo -y
apt install php8.1-filter -y
apt install php8.1-gd -y
apt install php8.1-xml -y
apt install php8.1-mbstring -y
apt install php8.1-openssl -y
apt install php8.1-posix -y
apt install php8.1-session -y
apt install php8.1-zip -y
apt install php8.1-zlib -y
apt install php8.1-mysql -y
apt install php8.1-imagick -y
apt install imagick -y
apt install php8.1-gmp -y
apt install php8.1-bcmath -y
```
+++ Php8.2
```
apt install php8.2 -y
apt install php8.2-ctype -y
apt install php8.2-curl -y
apt install php8.2-dom -y
apt install php8.2-fileinfo -y
apt install php8.2-filter -y
apt install php8.2-gd -y
apt install php8.2-xml -y
apt install php8.2-mbstring -y
apt install php8.2-openssl -y
apt install php8.2-posix -y
apt install php8.2-session -y
apt install php8.2-zip -y
apt install php8.2-zlib -y
apt install php8.2-mysql -y
apt install php8.2-imagick -y
apt install imagick -y
apt install php8.2-gmp -y
apt install php8.2-bcmath -y
```
+++ Php8.3
```
apt install php8.3 -y
apt install php8.3-ctype -y
apt install php8.3-curl -y
apt install php8.3-dom -y
apt install php8.3-fileinfo -y
apt install php8.3-filter -y
apt install php8.3-gd -y
apt install php8.3-xml -y
apt install php8.3-mbstring -y
apt install php8.3-openssl -y
apt install php8.3-posix -y
apt install php8.3-session -y
apt install php8.3-zip -y
apt install php8.3-zlib -y
apt install php8.3-mysql -y
apt install php8.3-imagick -y
apt install imagick -y
apt install php8.3-gmp -y
apt install php8.3-bcmath -y
```
+++

Dann noch einmal den service neustarten

```
service apache2 restart
```

# Nextcloud installieren

Lade die installer datei für Nextcloud runter und verschiebe sie in den richtigen Ordner

```
wget https://download.nextcloud.com/server/installer/setup-nextcloud.php
mv setup-nextcloud.php /var/www/html
```

dann noch dem html ordner die richtigen berechtigungen geben

```
chown www-data:www-data /var/www/html/ -R
```

dann musst du nur noch einen Datenbank benutzer erstellen!

Wenn du den Benutzer erstellt hast dann musst du nur noch auf die IP gehen