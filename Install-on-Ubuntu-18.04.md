# Installing on Ubuntu x64 18.04 LTS (standard GNOME flavour).
Possibly applicable to other Debian-based distributions, too.

Side note: GTK and LibGTK version
```
gtk-launch --version
# --> 3.22.30, however
whereis libgtk
# --- that indicated v. 2.0-0
```

Actual install
```
sudo apt install libgtk2.0-dev
sudo apt install libxtst-dev

cd cellwriter
# follow INSTALL
```

Run: 'Windows key' or click at top left 'Activities' menu. Then type "cellwriter" and Enter.