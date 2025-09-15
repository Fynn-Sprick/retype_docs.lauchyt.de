# Update von Debian 11 auf Debian 12

Mit diesem Command ersetzt zu alles von Bullseye (Debian 11) zu Bookworm (Debian 12)
```
sed -i 's/bullseye/bookworm/g' /etc/apt/sources.list
```
Dannach machst du
```
sudo apt update
```
dann
```
sudo apt dist-upgrade -y
```
Pass aber auf du musst zwischendurch Sachen bestätigen!