# Root login per SSH erlauben

# SSH Config anpassen

Die SSH Config editierst du mit diesem Command

```
nano /etc/ssh/sshd_config
```

in der Config datei kannst das hier einfach irgendwo einfügen

```
PermitRootLogin yes
```

Sobald du das eingefügt hast einmal den ssh dienst neustarten

```
service ssh restart
```

Fertig