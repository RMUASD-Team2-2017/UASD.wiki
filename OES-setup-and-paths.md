The OES requires the details specified below to run. The udev rules are copied from group 1.

# Gsm modem
Path: /dev/ttyGSM
The path is ensured in the file /etc/udev/rules.d/99-gsm.rules with content:
```
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6015", ATTRS{serial}=="DJ00GXC1", SYMLINK+="ttyGSM"
```

# External Gps
Path: /dev/ttyGPS
The path is ensured in the file /etc/udev/rules.d/99-gps.rules with content:
```
SUBSYSTEM=="tty", ATTRS{idVendor}=="1546", ATTRS{idProduct}=="01a6", SYMLINK+="ttyGPS"
```

# Pixhawk dronekit connetion:
Path: /dev/serial0

# Sniff to drone
Path: /dev/FC_SNIFF