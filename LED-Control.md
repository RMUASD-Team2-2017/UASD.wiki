### LED Control

[Per the documentation](http://developer.toradex.com/knowledge-base/gpio-(linux)#GPIO_Sysfs)

Import the required libraries  
```python
import time
import os.path
```
Then set the path variable for the gpio main setting folder  
`GPIO_PATH = "/sys/class/gpio"`

Example of GPIO configuration  
`GPIO_CHAN_NUM = "88"`
would the GPIO-10 on Toradex Viola as an active pin and then its function would be determined after its direction (in/out) and value(0/1) were set.

There is an example code in the Documents folder of the on-board computer.
**PLEASE INCLUDE THE EXAMPLE CODE HERE AS WELL**