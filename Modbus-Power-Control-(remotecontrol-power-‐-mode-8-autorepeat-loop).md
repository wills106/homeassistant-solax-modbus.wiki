## This page describes features that will appear in the near future

## Why use Modbus power control?

Normal power controls are written to EEPROM, so there are not well suited for use in automations as the automation might write too often. 
The Modbus power control commands (remotecontrol_xxx) are not stored in EEPROM and can be called as often as desired. The lifetime of these commands is however limited, so they need to be repeated frequently. Fortunately, this integration has an autorepeat option that makes these commands as easy to use as the normal power control parameters.

Solax has documented the remotecontrol commands for Gen4 (and higher) in this KB document:  [KB document]( https://kb.solaxpower.com/solution/detail/2c9fa4148ecd09eb018edf67a87b01d2)
In this page, we focus on the mode 8 type of remotecontrol. This mode 8 is capable of limiting the PV power, a feature that is interesting in times of negative injection of consumption prices. 



As we are still experimenting to find the proper controls that can be easily used by automations, the interfaces described below may still change. This may break automations based on these parameters.

A similar autorepeat mechanism is under development for mode 1


To be completed ...