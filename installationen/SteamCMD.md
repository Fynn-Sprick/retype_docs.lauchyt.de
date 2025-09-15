# SteamCMD installieren

Als erstes mal alles auf den neusten Stand bringen
```
apt update && apt upgrade -y
```
dann ein paar Pakete installieren die **wichtig** sind
```
apt install sudo curl lib32gcc-s1 screen tar -y
```

# Steam user erstellen

!!!
Steam nicht als root ausführen
!!!

```
sudo useradd -m steam
sudo passwd steam
```

nun als Steam user anmelden

```
sudo -u steam -s
cd /home/steam
```

# SteamCMD fertig installieren

Als erstes den Steam ordner erstellen

```
mkdir ~/Steam && cd ~/Steam
```

SteamCMD runterladen und entpacken

```
curl -sqL "https://steamcdn-a.akamaihd.net/client/installer/steamcmd_linux.tar.gz" | tar zxvf -
```

# SteamCMD starten

```
cd ~/Steam
./steamcmd.sh
```
