# SSH Key auf Server festlegen

Key in PuTTYgen öffnen

Public Key in ~/.ssh/authorized_keys einfügen

```
nano  ~/.ssh/authorized_keys
```

# SSH Config anpassen

Auf das anpassen

```
PermitRootLogin yes
PubkeyAuthentication yes
PasswordAuthentication no
```
