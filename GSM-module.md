## GSM setup

The GSM module was setup according to the documentation on [Team 1 wiki](https://github.com/RMUASD-Team1-2017/RMUASD/wiki/Serial-Communication) and [Toradex](https://www.toradex.com/blog/how-to-use-gsm-3g-4g-in-embedded-linux-systems) The kernel modules were replaced and the settings for the provider were modified accordingly. The connection is setup to be without authentication.

## Connection

The connection settings are in /etc/ppp spesificaly in `/etc/ppp/peers/provider`. The connection can be started by using  
`pon mobile-noauth`. Then it can be exited using `poff -a`.

#### Note  
The connection should appear in the output of `ifconfig`.