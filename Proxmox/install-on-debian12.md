# Proxmox auf Debian 12 installieren

Die Proxmox Repo einmal hinzufügen

```
echo "deb [arch=amd64] http://download.proxmox.com/debian/pve bookworm pve-no-subscription" > /etc/apt/sources.list.d/pve-install-repo.list
```

und einmal den GPG Key

```
wget https://enterprise.proxmox.com/debian/proxmox-release-bookworm.gpg -O /etc/apt/trusted.gpg.d/proxmox-release-bookworm.gpg 
```

Einmal alles updaten mit der Proxmox Repo

```
apt update && apt full-upgrade
```

Den Proxmox Kernel einmal installieren

```
apt install proxmox-default-kernel
```

Nun einmal neustarten

```
reboot
```

# Proxmox-ve installieren

Mit diesem Command einmal Proxmox-ve installieren

```
apt install proxmox-ve postfix open-iscsi chrony
```

# Linux Kernel löschen

Einmal die Linux Kernel löschen

```
apt remove linux-image-amd64 'linux-image-6.1*'
```

Nun noch einmal Grub updaten

```
update-grub
```

Nun noch das Package os-prober deinstallieren da es sonst probleme geben könnte

```
apt remove os-prober
```

Nun den Server noch einmal neustarten

```
reboot
```

# Proxmox Konfigurieren

Einmal noch Proxmox sich selber konfigurieren lassen

```
apt install proxmox-ve
```