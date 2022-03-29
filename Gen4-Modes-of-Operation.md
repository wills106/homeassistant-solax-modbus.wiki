# Gen4 Modes of operation
## Self Use
For most people, this will be the most common mode of operation.
In this mode, the home load will come from following sources in the given priority:
* Solar, for the amount of solar energy available
* Battery, as long as the batery State Of Charge (SOC) is above the "Selfuse Discharge Min SOC" level
* Grid, for the remaining missing power

Excess solar energy will go to Battery first, till the battery reaches the nearly full level.
Once the battery is nearly full, excess energy will go to the grid. 

The power sent to the grid can be limited with the "Export Control User Limit" parameter.
Battery charge and discharge currents can be limited with the "Battery Charge Max Current" and "Battery Discharge Max Current" parameters.

## Feedin Priority
## Manual Mode