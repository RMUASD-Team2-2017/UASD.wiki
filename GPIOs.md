> [Wiki](Home) ▸ [[Toradex Colibri VF61]] ▸ **GPIOs** 


# Access to GPIOs (Linux)

### [GPIO, Analog-In and PWM Pins on the Iris Carrier Board](http://docs.toradex.com/100069-iris-datasheet.pdf)

**Extension Connector (X16)**

-------

| Pin |    Signal Name    | Port |  I/O | Type Voltage|
|:-----:|-------------------|:--------------:|:-------:|:----:|
| 13 | SODIMM_98 (GPIO)  | 46 |  I/O | +3.3V|
| 14 | SODIMM_133 (GPIO) | 88 |  I/O | +3.3V|
| 15 | SODIMM_103 (GPIO) | 48 |  I/O | +3.3V|
| 16 | SODIMM_101 (GPIO) | 47 |  I/O | +3.3V|
| 17 | SODIMM_97 (GPIO)  | 50 |  I/O | +3.3V|
| 18 | SODIMM_85 (GPIO)  | 53 |  I/O | +3.3V|
| 19 | SODIMM_79 (GPIO)  | 49 |  I/O | +3.3V|
| 20 | SODIMM_45 (GPIO)  | 41 |  I/O | +3.3V|
| 22 | ANALOG_IN3 | ADC1SE9 | I | +3.3V |
| 23 | ANALOG_IN2 | ADC0SE9 | I | +3.3V |
| 24 | ANALOG_IN1 | ADC1SE8 | I | +3.3V |
| 25 | ANALOG_IN0 | ADC0SE8 | I | +3.3V |
| 36 | GND | PWR |
| 37 | PWM_A | 22,52 | O | +3.3V |
| 38 | PWM_B | 30 | O | +3.3V |
| 39 | PWM_C | 23 | O | +3.3V |
| 40 | PWM_D | 31,51 | O | +3.3V |

### [GPIO, Analog-In and PWM Pins on the Viola Carrier Board](http://docs.toradex.com/102879-colibri-arm-viola-carrier-board-datasheet.pdf)

**Extension Connector (X9)**

-------

| Pin |    Signal Name    | Port |  I/O | Type Voltage| Pull-Up/Pull-Down
|:-----:|-------------------|:--------------:|:-------:|:----:|:--:|
| 8  | SODIMM_135 (GPIO) | 89 | I/O | +3.3V |
| 9  | SODIMM_98 (GPIO)  | 46 | I/O | +3.3V |
| 10 | SODIMM_133 (GPIO) | 88 | I/O | +3.3V |
| 11 | SODIMM_103 (GPIO) | 48 | I/O | +3.3V |
| 12 | SODIMM_101 (GPIO) | 47 | I/O | +3.3V |
| 13 | SODIMM_97 (GPIO)  | 50 | I/O | +3.3V |
| 14 | SODIMM_85 (GPIO)  | 53 | I/O | +3.3V |
| 15 | SODIMM_79(GPIO)   | 49 | I/O | +3.3V |
| 16 | SODIMM_45 (GPIO)  | 41 | I/O | +3.3V |
| 17 | SODIMM_55 (GPIO)  | 39 | I/O | +3.3V | 100K to +3.3V
| 18 | SODIMM_63 (GPIO)  | 38 | I/O | +3.3V | 100K to +3.3V
| 34 | UART_C_TXD | 21 | O | +3.3V |
| 35 | UART_C_RXD | 19 | I | +3.3V |
| 36 | UART_B_TXD | 38 | O | +3.3V |
| 37 | UART_B_RXD | 36 | I | +3.3V |
| 38 | UART_B_RTS | 34 | O | +3.3V |
| 39 | UART_B_CTS | 32 | I | +3.3V |
| 41 | PWM_A | 22,52 | O | +3.3V |
| 42 | PWM_B | 30 | O | +3.3V |
| 43 | PWM_C | 23 | O | +3.3V |
| 44 | PWM_D | 31,51 | O | +3.3V |
| 47 | ANALOG_IN0 | ADC0SE8 | I | +3.3V |
| 48 | ANALOG_IN1 | ADC1SE8 | I | +3.3V |
| 49 | ANALOG_IN2 | ADC0SE9 | I | +3.3V |
| 50 | ANALOG_IN3 | ADC1SE9 | I | +3.3V |


**Audio Coonnector (X10)**

-------

| Pin |    Signal Name    | Port |  I/O | Type Voltage| Pull-Up/Pull-Down
|:-----:|-------------------|:--------------:|:-------:|:----:|:--:|
| 12  | SODIMM_75 (GPIO) | 91 | I/O | +3.3V |

### [GPIO mapping](https://www.toradex.com/community/questions/514/gpio-mapping.html)

[GPIO Alphanumeric to GPIO Numeric Assignment](http://developer.toradex.com/knowledge-base/gpio-alphanumeric-to-gpio-numeric-assignment#Vybrid) for Vybrid(VF61)

[Ref](http://developer.toradex.com/knowledge-base/gpio-(linux)) 

### Gui Tool
Through the GUI inteface the GPIOs can be configured with the `root@colibri_t20:~$ GPIOConfig` tool.

### Command line
`$ echo "port #" > /sys/class/gpio/export`
sets the port as an output
ex. `$ echo 189 > /sys/class/gpio/export`

`$ echo "in/out-depending on desired" > /sys/class/gpio/gpio'port #'/direction`
sets the port's direction as input or output.
ex. `$ echo "in" > /sys/class/gpio/gpio189/direction`
ex. `$ echo "out" > /sys/class/gpio/gpio189/direction`
