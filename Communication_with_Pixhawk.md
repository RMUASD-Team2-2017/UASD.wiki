
### Dronekit usage

Communication with the drone can work through the USB port by setting `stty -F /dev/ttyAMC0 #baudrate`
where #baudrate is the desired rate of the communication. 

The same port can be set when using dronekit.

`eg. "vehicle = connect("/dev/ttyAMC0", baud=921600 , wait_ready=True)"`

Also one could potentially use UART-C or UART-B(requires RTS/CTS) controls
UART-C corresponds to `/dev/ttyLP1` and UART-B to `/dev/ttyLP2`

### Issues that still exist(all attempted test and what didn't work)
Based on the [link](https://github.com/RMUASD-Team1-2017/RMUASD/issues/46) from the other team, the empty uartD.en file in the APM folder was created. Then the SYS_COMPANION parameter was changed to 921600.  

Tried to use both(not at the same time) UART-B and UART-C to communicate with the flight controller(Pixhawk 2) in the telemetry port 2 unfortunately without much success. The tx/rx cables were connected to their respective counterparts(rx/tx tx/rx). Also in attempt to eliminate connection issues even their mirror connections(rx/rx tx/tx) were tested with no alteration in the result. Communication was attempted with both 57600 and 921600 baudrate with similar results.

After that did not work in order to eliminate the possibility of the carrier board being faulty, the Viola board(soldered the GPIOS and UART ports) was used with the same effect. 

The problem that occurs is that with dronekit when trying to connect to the telemetry port and get the status and information from the Pixhawk after a few seconds the program  returns " timeout, no heartbeat in last 5 seconds". Even after trying to set a "heartbeat_timeout" parameter, to more than 20sec in the "connect" call of the dronekit program it did not make any change in the output message, it only delayed its print by the set amount of time. 

Tests were also conducted without the "wait_ready" parameter in dronekit. Those tests had as a target to "trick" dronekit in not waiting to get all the parameters thus attempting to see weather the issue lies with dronekit or the physical connection.

Also tested the connection with the FTDI cable, and while it worked on the computer with the same version of dronekit as the OES it still gave in the output "Link timeout, no heartbeat in last 5 seconds" but this time it also managed to "...link restored."" restore the link. However there were still no further information from the board.