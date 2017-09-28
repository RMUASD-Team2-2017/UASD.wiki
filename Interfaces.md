# Telemetry; OES to PX4

## Connections
| Device | S1  | S2  | S3  | S4  | S5  | S6  |
| ------ | ----| --- | ----| --- | ----| --- |
| PX4    | 5V  | RX  | TX  | CTS | RTS | GND |
| 3DR    | GND | CTS | 5V  | RX  | TX  | RTS |

## Wiring
_ crossed RX and TX _

| PX4 | S1  | S2  | S3  | S4  | S5  | S6  |
| --- | ----| --- | ----| --- | ----| --- |
| 3DR | S3  | S5  | S4  | S2  | S6  | S1  |