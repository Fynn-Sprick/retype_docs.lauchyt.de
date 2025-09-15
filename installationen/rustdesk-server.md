# RustDesk Server

Als erstes mal alles auf den neusten Stand bringen
```
apt update && apt upgrade -y
```
dann ein paar Packete installieren die **wichtig** sind
```
apt install sudo
```
# RustDesk Server installer script
Mit diesem Script kannst du den RustDesk Server direkt installieren
```
wget https://raw.githubusercontent.com/techahold/rustdeskinstall/master/install.sh
chmod +x install.sh
./install.sh
```