# Programme ins autostart packen (Desktop)

Du brauchst eine .sh datei die ausführbar ist die kannst du dann in den Autostart packen.

Du musst mit dem User für den du den Autostart bearbeiten willst angemeldet sein.

Sobald du mit dem User angemeldet bist gehst du in den "~/.config/autostart/" Ordner wenn dieser nicht exestiert kannst du ihn einfach erstellen mit mkdir.

In dem Ordner erstellst du dann eine Datei die z.B. remmina_autostart.desktop heißt.

```
nano remmina_autostart.desktop
```

in die Datei packst du folgendes rein:

```
[Desktop Entry]
Type=Application
Exec=/pfad/zum/start_remmina.sh
Hidden=false
NoDisplay=false
X-GNOME-Autostart-enabled=true
Name[de_DE]=Autostart
Name=Autostart
Comment[de_DE]=Autostart
Comment=Autostart
```

Dort kannst du noch alles nach deinen belieben anpassen, aber was wichtig ist das du in der 3. Zeile das Skript einfügst was im Autostart sein soll.