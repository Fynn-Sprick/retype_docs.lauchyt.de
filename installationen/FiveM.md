# Fivem Server installieren

Als erstes mal alles auf den neusten Stand bringen
```
apt update && apt upgrade -y
```
dann ein paar Packete installieren die **wichtig** sind
```
apt install xz-utils git screen -y
```
den FiveM Ordner erstellen
```
mkdir /home/FiveM
```
dannach die letzte version von FX runterladen.
[Hier](https://runtime.fivem.net/artifacts/fivem/build_proot_linux/master/) von der Neusten Version den Link kopieren.
```
wget "den link hier einfügen"
```
Dann die Datei einpacken
```
tar xf fx.tar.xz
```
Dann einfach nur noch starten
```
screen -AmdS Fivem /home/FiveM/start.sh && screen -rx Fivem
```
[Hier](https://keymaster.fivem.net) dann noch ein Key erstellen