A python class has been implemented to handle the interface to the pwm_cutter board and the human interaction LEDs. The implementation is based on RPi.GPIO.

It has the following functions to turn servo signals on and off:
```
enable_pwm()
disable_pwm()
```
The human interaction behaviors may be controlled with the following functions that corresponds to the described in the state table:

```
hi_off()
hi_flash_rotation()
hi_indicators()
hi_flash_rotation_indicators()
hi_siren()
hi_flash_rotation_siren()
hi_flash_rotation_indicators_siren()
hi_safe()
hi_landing()
hi_landing_siren()
```