
### Dronekit usage

Communication with the drone can work through the USB port by setting `stty -F /dev/ttyAMC0 #baudrate`
where #baudrate is the desired rate of the comunication. 

The same port can be set when using dronekit.

`eg. "vehicle = connect("/dev/ttyAMC0", baud=921600 , wait_ready=True)"`

Also one could potentially use UART-C or UART-B(requires RTS/CTS) controls
UART-C corresponds to `/dev/ttyLP1` and UART-B to `/dev/ttyLP2`

### Issues that still exist
Based on the [link](https://github.com/RMUASD-Team1-2017/RMUASD/issues/46) from the other team, the empty uartD.en file in the APM folder was created. Then the SYS_COMPANION parameter was changed to 921600.  

Tried to use both(not at the same time) UART-B and UART-C to communicate with the flight controller(Pixhawk 2) in the telemetry port 2 unfortunatelly without much success. 

