# Proxmox Cluster komplett löschen

Als erstes machst du 

```
pvecm delnode <Nodename>
```

dannach machst du einfach diese commands

```
systemctl stop pve-cluster
pmxcfs -l
rm /etc/pve/corosync.conf
killall pmxcfs
systemctl start pve-cluster
```

dann nur noch den node ordner löschen den du unter /etc/pve/nodes findest

```
rm /etc/pve/nodes/<Nodename>
```

Fertig!