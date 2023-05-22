# WIP

# Energy Storage Control Switch

## Auto Mode - No Grid Charge
> Description
## Timed Charge/Discharge - No Grid Charge
> This retains the functionality of the timed charge/discharge mode but limits the battery charging to solar only.
## Auto Mode
> Description
## Timed Charge/Discharge
> Description
## Off-Grid Mode
> Description
## Battery Awaken
> Description
## Battery Awaken + Timed Charge/Discharge
> Description
## Backup/Reserve
> Description

# Timed Charge / Discharge
**(At present HA before 2023.6 doe not support time entities, so the time is split into separate number entities)**

There are three charge / discharge blocks available. (The other blocks end with 2 & 3)

Each block consists off:
* 'timed_charge_start_h'
* 'timed_charge_start_m'
* 'timed_charge_end_h'
* 'timed_charge_end_m'
* 'timed_discharge_start_h'
* 'timed_discharge_start_m'
* 'timed_discharge_end_h'
* 'timed_discharge_end_m'

Within 120s of making your first change the corresponding "Update Charge/Discharge Times" button needs to be pressed, otherwise the number will revert back to the stored value.

These values will only be written to the Inverter after pressing the "Update Charge/Discharge Times" button this is due to all 8 time entities need to be written as a single 'write_registers' block.