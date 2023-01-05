# List of Known Working Inverters

## Ginlong Solis

### Single Phase

RHI-nK-48ES-5G (lowercase n indicates Inverter size, ie 6kW)
- Use plugin_solis

Known Serials
- 6031
- 1031

### Three Phase

RHI-3PnK-HVES-5G (lowercase n indicates Inverter size, ie 10kW)
- Use plugin_solis

Known Serials
- 110CA

## Sofar Solar

### Single Phase

#### Hybrid

HYDxxxxES
- Use plugin_sofar_old

Known Serials
- ZE1E
- ZM1E

### Three Phase

#### Hybrid

![Image of SP1ES](https://user-images.githubusercontent.com/18155231/197251406-e9ccb74c-3022-4331-8e23-6be2cbc9e7be.png)

HYDxxKTL
- Use plugin_sofar

Known Serials
- SP1
- SP2

#### PV Only

4.4 KTLX-G3
- Use plugin_sofar

Known Serials
- SS2E

## SolaX Gen2

### Single Phase

![Image of SK-TL](https://user-images.githubusercontent.com/18155231/161395577-ebb13fd8-d6b5-4001-8048-cce119299a7b.png)

SK-TL (External BMS)

Known Serials
- L30E
- L37E
- L50E

SK-SU (Built in BMS)

Known Serials
- U30E
- U37E
- U50E

### Three Phase

?

## SolaX Gen3

### Single Phase

#### AC / RetroFit

X1-AC-n.n

![image](https://user-images.githubusercontent.com/11804014/164073702-60db63d1-93a6-49f7-85cd-bb14f1d5a953.png)

> Must be connected by serial Modbus.

Known Serial Numbers
- XAC36 (3.6kW version)

#### Hybrid

![image](https://user-images.githubusercontent.com/18155231/160693214-5b61caa1-2ffc-4fd4-a9f3-9db1c45c29dc.png)

X1-Hybrid-n.n-x-x

Known Serial Numbers
- H1E
- HCC
- HUE
- XRE

#### PV Only

xxx

### Three Phase

#### AC / RetroFit

X3-Fit-nn.nx

> Must be connected by serial Modbus.

Known Serial Numbers
- F3D
- F3E

#### Hybrid

X3-Hybrid-nn-x-x

X3-Hybrid-n.n-x-x

Known Serial Numbers
- H3DE
- H3PE
- H3UE

## SolaX Gen4 (Qcells Q.VOLT HYB-G3)
> The Gen4 inverters (currently) do not listen to the modbus requests over the Ethernet/Wifi/TCP port. An external RS485 adapter is required. See [Gen4-Installation-Notes](Gen4-Installation-Notes) wiki page.

### Single Phase

X1-Hybrid-n.n-x

> Must be connected by serial Modbus.

Known Serial Number
- H43
- H450
- H460
- H475

### Three Phase
![image](https://user-images.githubusercontent.com/11804014/160820148-64e35340-2122-4400-a76b-f14401f5cb93.png)

X3-Hybrid-n.n-x

> Must be connected by serial Modbus.

Known Serial Numbers
- H34A
- H34B
- H34T

X3-RetroFit

> Must be connected by serial Modbus.

Known Serial Numbers
- PRI

## Other SolaX Inverters

### Three Phase

X3 MIC

> Must be connected by serial Modbus.
> Don't poll below 5s, don't perform initial connection while Inverter asleep!

Known Serial Numbers
- MC10
- MC20
- MP15
- MU80

## Untested or in Early Development Phase

### Single Phase

#### Ginlong Solis
Try plugin_solis & plugin_solis_old

Known Serial Numbers
- ???

#### Sofar Solar
Try plugin_sofar & plugin_sofar_old

Known Serial Numbers
- ???

#### SolaX X1-Mini-n.n-G3 / X1-Boost

SolaX Mini Inverters are not supported at the moment.
Despite communicating over a RS485 connection they do no speak Modbus.
SolaX Boost are unknown.

Known Serial Numbers
- MXA
- XB3
- XM3

### Three Phase

#### Ginlong Solis
Try plugin_solis & plugin_solis_old

Known Serial Numbers
- ???

#### Sofar Solar
Try plugin_sofar & plugin_sofar_old

Known Serial Number
- ???