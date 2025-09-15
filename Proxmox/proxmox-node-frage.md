# Proxmox node mit Fragezeichen

Wenn deine Proxmox Node mal fragezeichen bei den VMs/LXCs und Storage anzeigt führe einfach diese Commands in der Shell aus

```
service pve-cluster stop
service pve-cluster start
service pveproxy restart
service pvedaemon restart
service pvestatd restart
```