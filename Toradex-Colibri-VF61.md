> [Wiki](Home) ▸ **Toradex Colibri VF61**

# Toradex Colibri VF61

### Install dependencies
On an ubuntu-based system execute the following commands to get the system up and running for use with theboard

```bash
sudo dpkg --add-architecture i386 #if x64 architecture
sudo apt-get update
sudo apt-get install dosfstools e2fsprogs gawk mtools parted
sudo apt-get install zlib1g:i386 liblzo2-2:i386 libuuid1:i386 libusb-1.0-0:i386
```
### Install and Configure Serial Monitor
Install minicom to be able to communicate with the board via the serial bus  
`sudo apt-get install minicom`  
Run minicom as admin with the settings option `-s`
Change the `Serial port setup` to:

```
A -    Serial Device      : /dev/ttyUSB0                              
B - Lockfile Location     : /var/lock                                 
C -   Callin Program      :                                           
D -  Callout Program      :                                           
E -    Bps/Par/Bits       : 115200 8N1                                
F - Hardware Flow Control : No                                        
G - Software Flow Control : No                                        

Change which setting?                                              
```
save and exit.

Run again as normal user and `Ctrl+A` then `M` to start monitoring the serial port
Leave the terminal open

### Preparation

Follow the instructions [here](http://developer.toradex.com/knowledge-base/flashing-linux-on-vybrid-modules#Preparation) to prepare the SD-Card.

Connect the computer with the `UART-A` of the `IRIS board`
Power-on the board and press space to cancel the boot sequence
Follow the the [instructions](http://developer.toradex.com/knowledge-base/flashing-linux-on-vybrid-modules#Flashing_using_Eboot_WinCE_Toradex_Bootloader) to install the OS.

### Using the OS
The default the user-name is `root` and one can log-in without a password with admin privileges

### Install Debian and ROS on VF61

Based on the references [on this](https://www.toradex.com/community/questions/2885/how-can-i-install-debian-on-colibri-vf61.html) and [this](https://www.toradex.com/community/questions/2311/could-ros-robot-operating-system-run-on-toradex-ar.html) forum posts an attempt was made to install [Debian armel](https://www.debian.org/ports/arm/) on the system, unfortunately without much success(18-09-2017).
Attempts were also made to install ROS on the excisting OS(Ångström) but since the supported version was ROS-Hydro and the installation was exiting with errors the aproach changed.

### Dronekit installation

Install the required packages

`opkg update`  
`opkg install python-numpy gcc python-dev libxml2 libxml2-dev pymavlink pymavlink-dev binutils python-lxml-dev libxslt-dev`

Then install Dronekit  
`CFLAGS="-Wno-switch" pip install dronekit pymavlink==2.2.5`

and optionally dronekit-sitl  
`CFLAGS="-Wno-switch" pip install dronekit-sitl pymavlink==2.2.5`

### Dronekit usage (untested yet)

Communication with the drone can work through the USB port by setting `stty -F /dev/ttyAMC0 #baudrate`  
where #baudrate is the desired rate of the comunication. 

The same port can be set when using dronekit.  
`eg. "vehicle = connect("/dev/ttyAMC0", baud=921600 , wait_ready=True)"`

Also one could potentially use UART-C or UART-B(requires RTS/CTS) controls
UART-C corresponds to `/dev/ttyLP1` and UART-B to `/dev/ttyLP2`

Tried to use both(not at the same time) UART-B and UART-C to communicate with the flight controller(Pixhawk 2.1) in the telemetry port 2 unfortunatelly without much success. 