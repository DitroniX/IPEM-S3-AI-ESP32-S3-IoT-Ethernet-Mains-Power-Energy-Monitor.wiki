The **IPEM S3-AI** has a number of jumpers, which help configure the board.

These are all 2mm Jumpers.  Some just connect two pins, some are used on three pin headers, so be aware if which side of the three.

## Jumper 'Areas'

The jumpers have areas of the board which can be configured.

* Board Power
* AC Voltage Inputs
* Current Inputs
* ATM90E36 Configuration
* RS485 120R Terminating Load
* GPIO or ADC Input

## Board Power

The first thing you will need to do is power the board.  This can be from any of the below:

* USB Power (Typically when developing Code, although the board will power from this)
* DC Power (Using the AC/DC Input 5-20V)
* AC Power (Using the AC/DC Input 5-20V)
* AC Input for Voltage sampling and 'bridging' the AC to AC/DC Supply
* PoE, Power-Over-Ethernet

## Default (Baseline)

The default board jumpers are those that relate to Single Phase, three Current input operation.

![IPEM SIX - Baseline Default Jumpers Single Phase](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20Baseline%20Default%20Jumpers%20Single%20Phase.png)

## DUAL ATM90E32AS

The **IPEM SIX** has TWO independent ATM90E32AS Mains monitoring devices.  

Although these share the same mains AC sense inputs, the current monitoring is totally independent, so 2 Banks of 3 current inputs = 6 Inputs.

## Voltage

### Single Phase

_Info to Follow_

### Split Phase

_Info to Follow_

### Three Phase

_Info to Follow_

## Current

### Default CT Clamps

_Info to Follow_

### Default Rogowski Coils

_Info to Follow_

## ATM90E32

### Power Modes

# RS485

### Termination 120 Ohm Resistor Load

_Info to Follow_


## ADC Input and GPIO

_Info to Follow_

## Galvanically Isolated OPTO Isolator Output

_Info to Follow_







