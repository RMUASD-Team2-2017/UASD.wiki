# Safety switch
To disable the IO safety switch on the Here GNSS change parameter `CBRK_IO_SAFETY` to `22027`; see more at [Safety switch](https://pixhawk.drotek.com/en/qgroundcontrol/safety%20switch.html)

# Power system
The batterie types provided for the course are:
1. Desire Power V8Series, 3S1P LiPo battery, 6200mAh, 35C 217.0A Continuous, 70C 434.0A Burst
2. Gens ace, 3S1P LiPo battery, 6000mAh, 35C (supposedly continuous)

The battery monitor on the drone has given some headaches since it is showing a lower voltage when the drone is flying or in use; this is not a problem when the drone is unarmed. Michael from Sky-Watch suggested measuring the load drop on the battery under full power and changing the cell voltage drop parameter (`BAT_V_LOAD_DROP`) accordingly; the voltage drop on the battery was measured to ~1.1V for all 3 cells and `BAT_V_LOAD_DROP` was changed to `0.35` instead of the default `0.30`. Changing the `BAT_V_LOAD_DROP` parameter did not solve the problem, or at least not to a sufficient degree. Michael then suggested to change the minimum and maximum voltage of the cells to change the range and also calibrating the battery monitor for each battery, separately.

## Flight time test
The test was conducted at an ambient temperature of 9 degC with a wind speed of 8 kt from the South. The drone was kept in a constant position using position hold during the entire test; only with a couple of landings to manually ensure the battery SoC.

### Battery type 1
The time from SoC 100% to ~20% (returning to 25% to 30% after chemically settling) is ~11min.

<em>2 batteries used for the test<em>

### Battery type 2
The time from SoC 100% to ~20% (returning to ~30% after chemically settling) is ~12min.

<em>1 battery used for the test<em>


