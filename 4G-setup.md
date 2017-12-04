# Using the modem as a network interface
The modem provided by SDU required no setup, as it out of the box appeared as a eth interface.

It is thus only required to add a script to get the correct default gateway.

## Configure routing
The default routing uses the eth0, at least when it is connected to a gateway (when the pi is controlled through eth0). To access the internet the default route needs to be changed. Create the file `/etc/network/if-up.d` and add the following content:
```
#!/bin/bash
if [ "$IFACE" = eth0 ] || [ "$IFACE" = eth1 ] ; then
    sudo route del -net default gw 192.168.3.1 # Delete the eth0 rule
fi
```

This does not seem to work when the ethernet cable is hotplugged. A hotfix call the same delete command as above from `.bashrc`.

# Using network manager
This setup worked out of the box with the modem lent from Lorenz Technology.
## Network manager
The 4G is setup using the command line interface for NetworkManager and ModemManager. None of these are standard and may be installed using:
```
sudo apt-get install usb-modeswitch
sudo apt-get install network-manager
```

## 4G setup
Connect the modem and boot the RPi. Status information should appear in the ModemManager service status:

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

## Configure routing
The default routing uses the eth0, at least when it is connected to a gateway (when the pi is controlled through eth0). To access the internet the default route needs to be changed. Create the file `/etc/network/if-up.d` and add the following content:
```
#!/bin/bash
if [ "$IFACE" = ppp0 ]; then
    4G_GATEWAY=$(ifconfig | grep 'P-t-P' | cut -d: -f3 | awk '{print $1}')
    sudo route add -net default gw $4G_GATEWAY netmask 0.0.0.0 dev ppp0 metric 1 # Make a rule with low metric
    sudo route del -net default gw 192.168.3.1 # Delete the eth0 rule
    sudo route del -net default gw $4G_GATEWAY netmask 0.0.0.0 dev ppp0 metric 1024 # Delete the auto generated rule
fi
```

Make the file executable and reboot
```
sudo chmod +x ppp0gateway
sudo reboot
```

Wait for the cyan light to be constant before accessing via ssh. Otherwise the if-up script does not seem to work correctly.

It should now be possible to ping using DNS, eg. google.com.

# Color codes
The diode on a Huawei E3372 should be **cyan** when a 4G connection is obtained.
Other colors:

* Blinking green twice every 2 sec: The LTE modem is powered on.
* Blinking green once every 0.2 sec: The software of the LTE modem is being upgraded.
* Blinking green once every 2 sec: The LTE modem is registered with a 2G network.
* Steady green: The LTE modem is connected to a 2G network.
* Blinking blue once every 2 sec: The LTE modem is registered with a 3G network.
* Steady blue: The LTE modem is connected to a 3G network.
* Blinking cyan once every 2 sec: The LTE modem is registered with a LTE network.
* Steady cyan: The LTE modem is connected to a 4G/LTE network.
* Off: The LTE modem has been removed.