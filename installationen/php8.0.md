# Php Repositorys hinzufügen

Als erstes mal alles auf den neusten Stand bringen
```
apt update && apt upgrade -y
```
dann ein paar Pakete installieren die **wichtig** sind
```
apt install apache2 lsb-release ca-certificates apt-transport-https software-properties-common gnupg2 sudo -y
```

Dann die APT Repository hinzufügen
```
echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/sury-php.list
```

Dann den Key noch
```
wget -qO - https://packages.sury.org/php/apt.gpg | sudo apt-key add -
```

dann noch updaten
```
apt update && apt upgrade -y
```
FERTIG!