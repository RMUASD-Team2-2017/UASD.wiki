# Network manager
The 4G is setup using the command line interface for NetworkManager and ModemManager. None of these are standard and may be installed using:
```
sudo apt-get install usb-modeswitch
sudo apt-get install network-manager
```

# 4G setup
Connect the modem and boot the Rpi. Status information should appear in the ModemManager service status:

`sudo service ModemManager status`

A gsm connection should also show up in:

`mmcli dev`

If the modem is recognized the setup can be continued with the command line interface:
```
sudo nmcli con edit type gsm con-name 4G
set connection.autoconnect yes
set gsm.apn internet
verify # Should output ok
save
activate # Open the connection now
quit
 
# The connection may now be found using
nmcli con show
```

NOTE: These settings apply to a TDC sim-card.

# Color codes
The diode on a Huawei E3372 should be **cyan** when a 4G connection is obtained.
Other colors:

* Blinking green twice every 2 sec: The LTE E8372 is powered on.
* Blinking green once every 0.2 sec: The software of the LTE E8372 is being upgraded.
* Blinking green once every 2 sec: The LTE E8372 is registered with a 2G network.
* Steady green: The LTE modem is connected to a 2G network.
* Blinking blue once every 2 sec: The LTE modem is registered with a 3G network.
* Steady blue: The LTE modem is connected to a 3G network.
* Blinking cyan once every 2 sec: The LTE modem is registered with a LTE network.
* Steady cyan: The LTE modem is connected to a 4G/LTE network.
* Off: The LTE modem has been removed.