# PhpMyAdmin installieren

Als erstes mal alles auf den neusten Stand bringen
```
apt update && apt upgrade -y
```
dann ein paar Pakete installieren die **wichtig** sind
```
apt install unzip apache2 sudo -y
```

# Datenbank installieren

Entweder installierst du MariaDB oder MySQL 8
[!ref](mariadb.md)
[!ref](Mysql-8.md)

# PHP installieren

Zuerst das hier machen!
[!ref](php8.0.md)

Installier bitte noch PHP, wenn du es noch nicht gemacht hast
+++ Php8.1
```
apt install php8.1 -y
apt install php8.1-json -y
apt install php8.1-mbstring -y
apt install php8.1-zip -y
apt install php8.1-gd -y
apt install php8.1-xml -y
apt install php8.1-curl -y
apt install php8.1-mysql -y
```
+++ Php8.2

+++

# PHPMyAdmin installieren

Wenn du PHP erfolgreich installiert hast kannst du PHPMyAdmin runterladen
```
wget https://files.phpmyadmin.net/phpMyAdmin/5.2.1/phpMyAdmin-5.2.1-all-languages.zip
```
Nachdem du PHPMyAdmin runtergeladen hast musst du es noch entpacken und den Ordner Richtig bennen
```
unzip phpMyAdmin-5.2.1-all-languages.zip -d /var/www
mv -v /var/www/phpMyAdmin-5.2.1-all-languages /var/www/phpMyAdmin
```
Damit PHPMyAdmin ohne probleme funktioniert musst du dem Ordner noch die richtigen Rechte geben
```
chown -Rfv www-data:www-data /var/www/phpMyAdmin
```
Du musst dann noch Apache2 sagen was wo die Website zufinden ist dafür gehe in die Datei
```
nano /etc/apache2/sites-available/phpmyadmin.conf
```
und füge dort das alles ein
```
<VirtualHost *:9000>
ServerAdmin webmaster@localhost
DocumentRoot /var/www/phpMyAdmin

<Directory /var/www/phpMyAdmin>
Options Indexes FollowSymLinks
AllowOverride none
Require all granted
</Directory>
ErrorLog ${APACHE_LOG_DIR}/error_phpmyadmin.log
CustomLog ${APACHE_LOG_DIR}/access_phpmyadmin.log combined
</VirtualHost>
```
Da PHPMyAdmin mit dieser Konfiguration nur auf Port 9000 hört muss das der Webserver auch noch wissen das dies auch so ist daher füge in die datei
```
nano /etc/apache2/ports.conf
```
das hier ein
```
Listen 9000
```
du musst nun das Webpanel noch aktivieren
```
a2ensite phpmyadmin.conf
```
damit auch alles übernommen wird musst du den WebServer noch neustarten
```
systemctl restart apache2
```
danach kannst du PHPMyAdmin über
```
http://<dein-Server-ip>:9000
```
auf PHPMyAdmin zugreifen