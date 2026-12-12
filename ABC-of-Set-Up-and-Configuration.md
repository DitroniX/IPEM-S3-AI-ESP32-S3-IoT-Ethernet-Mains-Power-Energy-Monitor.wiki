**It is important to understand the ABC basics** of **IPEM S3-AI** and how the board safely measures a range of information from your Mains Electricity installation.


# Connections

_To Follow_

# Jumpers

A range of jumper configurations are made available.  

_To Follow_

# Measurement Options

The **IPEM S3-AI** is capable of measuring a range of Mains electrical  installation configurations.

-   Single phases (Up to 3 individual current inputs on the same installation, such as ring, kitchen and garage)
-   Two phase, Dual phase and Split phase (Typically for USA i.e. 2 x 110V)
-   Three-phase three-wire (3P3W, Y or Δ), systems (3 x Live)
-   Three-phase four-wire (3P4W, Y0, Three Phase Live with Neutral)

These measurement options are through a combination of 

## Accurate Monitoring

In order to accurately monitor both the AC Voltage and Current, the **IPEM S3-AI** incorporates a dedicated [ATM90E36A](https://ditronix.github.io/projects/ipem-s3-ai/ATM90E36-Variables-and-Functions.html) high-performance, poly-phase energy metering IC designed for precise AC mains power monitoring.

The **IPEM S3-AI** board interfaces the ATM90E36A, at the correct electrical levels, in order that it performs with the accuracy of your property electric meter.  Data is then collected via the ESP32-S3 and sent out, via Wi-Fi, Ethernet or RS485 to your Home Automation, or other IoT system in use.

![ATM90E36](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/ATM90E36A%20Background.png)

[ATM90E36 Datasheet](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Atmel%20M90E36A%20Datasheet%20(Annotated).pdf)

# AC Inputs

The **IPEM S3-AI** board has the following inputs:

 - Three Mains AC Voltage sensing Inputs V1, V2 and V3. 
 - Four Current AC sensing Inputs Ch1, Ch2, Ch3 and ChN.

## Mains Voltage

The [Mains AC Voltage sensing Inputs](https://ditronix.github.io/projects/ipem-s3-ai/AC-Mains-Voltage-Sense-Input.html) are used to sense:
 - Mains Voltage (i.e. 110V, 240V)
 - Mains Frequency (i.e. 50Hz or 60Hz).
 - Direction of Power Flow (Such as Import or Export).

This is safely achieved via a Mains Transformer to provide a low ~12V AC voltage (such as from a Bell Transformer).  

The transformer also provides the important Galvanic Isolation, Electrical Safety, between the Mains electricity and the low voltage board.  

Most users use a Bell Transformer, such as a GreenBrook DAT01A. or TLC TC TR7.  

**Important: You could use a 'wall wart' type AC power supply but this MUST be an AC _transformer _type and NOT a switched mode.**


### Single Phase

When sensing Single phase installation, only V1 is used.  

A [single mains transformer](https://ditronix.github.io/projects/ipem-s3-ai/AC-Mains-Voltage-Sense-Input.html#transformers) is used across all three AC inputs V1, V2, and V3.

 In this instance, set of '[PCB jumpers](https://ditronix.github.io/projects/ipem-plus/Jumper-Configurations.html)' are used to 'electrically short' V1, V2 and V3 together.  

*NB. You could do the same simply by externally electrically linking V1, V2 and V3.*

### Split Phase

When sensing Split phase installation, only V1 and V3 are used.   In this instance, set of '[PCB jumpers](https://ditronix.github.io/projects/ipem-s3-ai/Jumper-Configurations.html)' are used to correctly configure the unused inputs.

Separate AC inputs are used for each phase, so you need to use [V1 and V3](https://ditronix.github.io/projects/ipem-s3-ai/AC-Mains-Voltage-Sense-Input.html#transformers).  

### Three Phases

When sensing voltages in a Three phase installation, all three AC Voltage inputs are used, V1, V2 and V3.   

In this instance, no '[PCB jumpers](https://ditronix.github.io/projects/ipem-s3-ai/Jumper-Configurations.html)' are used.  

Separate AC inputs are used for each phase, so you need to use [V1, V2 and V3](https://ditronix.github.io/projects/ipem-s3-ai/AC-Mains-Voltage-Sense-Input.html#transformers). 

## Mains Current Monitoring

The **IPEM S3-AI** has four current inputs, Ch1, Ch2, Ch3 and ChN. Select the sensor path for each channel using the board jumpers. Match the current input to its voltage phase for power measurements.

- [CT Clamps](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) covers the 100 A / 50 mA quick start, clamp selection, and input and clipping checks.
- [Rogowski Coils](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils) covers raw and integrated coils, jumper settings, calibration, and bench checks.
- [ATM90E36A firmware example values](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values) gives the standard calibration values, gain and register settings, and 20 A, 50 A and 100 A bench examples.

[Current and power monitoring overview](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power-Monitoring) · [Jumper configuration](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Jumper-Configurations)

### Current Clamp or Rogowski Cables

Most current sensors come with a short cable but in the real world, we need longer cables to go between the **IPEM S3-AI** and the meter tails, or consumer unit, for example.

You may extend the two wires from the current sensors but ideally using twisted pair or screened cable.   This is to prevent electrical noise being picked up and interfering with the sensors low voltage output.

The ideal cable is CAT5 Ethernet cable, as this has four twisted pairs and is also sometimes screened.

If using CAT5, you only need to use ONE pair and this cable can be up to around 100M long!  This obviously depends on your installation but long runs work fine and is a cheap way to extend the cable length.

It is also possible to connect a current sensor to each pair, so up to four pairs, one a single cable.

# Configurations

## [Single Phases](https://ditronix.github.io/projects/ipem-s3-ai/Jumper-Configurations.html#single-phase)

Up to 3 individual current inputs on the same installation, such as ring, kitchen and garage.

Only the AC Voltage V1 is used.  You need to set the PCB Jumpers

AC Voltage sense input is from a transformer.

THREE Current inputs may be used, to CT1, CT2 and CT3


## [Two Phase, Dual Phase and Split Phase](https://ditronix.github.io/projects/ipem-s3-ai/Jumper-Configurations.html#split-phase)

Typically for USA i.e. 2 x 110V

AC Voltage sense inputs from transformer, are to V1 and V3.

TWO Current inputs are to CT1 and CT3

## [Three-Phase](https://ditronix.github.io/projects/ipem-s3-ai/Jumper-Configurations.html#three-phase) Three-Wire (3P3W, Y or Δ), Systems (3 x Live)

AC Voltage sense inputs from transformer, are to V1, V2 and V3.

THREE Current inputs are to CT1, CT2 and CT3


## [Three-Phase](https://ditronix.github.io/projects/ipem-s3-ai/Jumper-Configurations.html#three-phase) Four-Wire (3P4W, Y0, Three Phase Live with Neutral)

AC Voltage sense inputs from transformer, are to V1, V2 and V3.

FOUR Current inputs are to CT1, CT2, CT3 and CTN