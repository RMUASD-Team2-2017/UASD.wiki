# Telemetry; 3DR to PX4

The PX4 uses a 6 pin JST GH connector whereas the 3DR telemetry port uses a 6 pin Molex Picoblade connector; note that the signal order is not the same in the two connectors.

The PX4 also comes with a 6 pin JST GH to 6 pin Hirose DF13 (not the same as 6 pin Molex Picoblade even though they look similar).

Refer to [LambDrive](https://www.lambdrive.com/depot/Robotics/Controller/PixhawkFamily/Connector/index.html) for connectors.

## Connections
| Device    | S1  | S2  | S3  | S4  | S5  | S6  |
| --------- | ----| --- | ----| --- | ----| --- |
| PX4       | 5V  | RX  | TX  | CTS | RTS | GND |
| 3DR Clone | GND | CTS | 5V  | RX  | TX  | RTS |

PX4 and the original 3DR telemetry module uses the same wiring order; see [image](http://www.robotshop.com/blog/en/files/3dr-radio-pinout1.jpg)

## Wiring
3DR signal order adapted to the PX4 signal order.

_crossed RX and TX_

| PX4       | S1  | S2  | S3  | S4  | S5  | S6  |
| --------- | ----| --- | ----| --- | ----| --- |
| 3DR Clone | S3  | S4  | S5  | S2  | S6  | S1  |

## Sniffing
The wiring are as follows:
 - Black: GND
 - Yellow: Drone TX and GCS RX
 - Red: Drone RX and GCS TX

## Telemetry setup
The original 3DR modules are setup as follows:
 - NETID: 101

The fake 3DR modules are setup as follows:
 - NETID: 100

## Drivers
[SILICON LABS](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers)