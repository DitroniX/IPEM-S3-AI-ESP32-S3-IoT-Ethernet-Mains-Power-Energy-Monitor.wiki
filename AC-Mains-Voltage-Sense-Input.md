The **IPEM S3-AI** has been designed to be flexible and whilst providing Energy Monitoring functionality, it also has many options for experimenting.

## AC Monitoring
All AC Mains is safely and galvanically isolated using a low voltage transformer. Examples are bell transformers.

Supports AC Monitoring Around The [World](https://en.wikipedia.org/wiki/Mains_electricity_by_country)
Europe and UK which typically is 230 V @ 50 Hz

With ranges around 216 V to 253 V
USA and Canada which typically is 120 V or 230 V @ 60 Hz

With ranges around 114 V to 126 V
Japan which typically is 100 V @ 50 Hz or 60 Hz

Eastern Japan is 50 Hz, and Western Japan is 60 Hz

World typically is 220V-240 V @ 50 Hz

## AC Voltage Inputs

The boards have a four input terminal block, which allows you to provide a _low voltage_ AC 'signal' which is used by the ATM90E36, to synchronise the mains electricity sinewave and determine the flow of energy, i.e. import and export.

A low voltage AC signal (8 to 12V AC RMS), is typically provided, for safety reasons, via SELV mains transformer.  

Most users use a Bell Transformer, such as a GreenBrook DAT01A. or TLC TC TR7.   You could use a 'wall wart' type AC power supply but this MUST be an AC _transformer _type and NOT a switched mode.

### Jumpers

[Jumpers](https://ditronix.github.io/projects/ipem-s3-ai/Jumper-Configurations.html) are used to configure the type of Voltage and current use.

## AC Current

[AC Current Monitoring](https://ditronix.github.io/projects/ipem-s3-ai/AC-Current-and-Power-Monitoring.html)

## Inputs

These low voltage AC signal connections go to the ATM90E36 ATM_V1P, ATM_V2P and ATM_V3P inputs.

The AC inputs are used for sensing the mains 50Hz to 60Hz sinewave and from this, the ATM90E36 can both detect, along with monitoring the current AC sinewave, the direction of current flow. For example, importing energy or exporting energy.

AC Voltage Input Connections are:

* 1 - Phase 1
* 2 - Phase 2
* 3 - Phase 3
* COM - Common

![](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/AC%20Three%20Phase%20Sinewave%20Plot.jpg)

### **AC Voltage**

The AC input voltage needs to be roughly 8V to 12V, with a maximum of around 20V RMS.

* If the input is too low, the AC waveform can get noisy and not get detected correctly leading to erratic voltage readings.
* If the input is too high, the AC waveform can get noisy or distorted and not get detected correctly leading to erratic voltage readings.

### **Transformers**

The tables below show example transformers for different monitoring setups. Some can be used for voltage sensing only. Others can also power the board if their VA rating is suitable.

#### Transformer examples

A dash indicates a value that was unavailable in the source table. Values marked † are calculated by multiplying the listed secondary voltage by the listed secondary current in amperes. These values are not manufacturer-published values.

| <strong class="transformer-table-heading" style="white-space: nowrap">Manufacturer</strong> | Part | <strong style="white-space: nowrap">Primary</strong><br><strong style="white-space: nowrap">(V AC)</strong> | <strong style="white-space: nowrap">Secondary</strong><br><strong style="white-space: nowrap">(V AC)</strong> | VA | Current | Off-load<br><strong style="white-space: nowrap">(V AC)</strong> | Notes |
| --- | --- | ---: | ---: | ---: | --- | ---: | --- |
| ASN | <span style="white-space: nowrap">AF2006-E-0035-090-S</span> | 230 | 9 | <span style="white-space: nowrap">0.35</span> | 39 mA | 14.5 | PCB |
| ASN | <span style="white-space: nowrap">AF2006-E-0035-120-S</span> | 230 | 12 | <span style="white-space: nowrap">0.35</span> | 39 mA | 19.5 | PCB |
| ASN | <span style="white-space: nowrap">AF2006-U-0035-090-S</span> | 115 | 9 | <span style="white-space: nowrap">0.35</span> | 39 mA | 14.5 | PCB |
| ASN | <span style="white-space: nowrap">AF2006-U-0035-120-S</span> | 115 | 12 | <span style="white-space: nowrap">0.35</span> | 39 mA | 19.5 | PCB |
| Block | <span style="white-space: nowrap">VB035112</span> | 230 | 12 | <span style="white-space: nowrap">0.35</span> | — | — | PCB |
| Carel | <span style="white-space: nowrap">TRA12UN100</span> | 240 | 12 | <span style="white-space: nowrap">3</span> | 300 mA | 13.8 | Chassis |
| Carel | <span style="white-space: nowrap">TRA12UN111</span> | 110 | 12 | <span style="white-space: nowrap">3</span> | 300 mA | 13.8 | Chassis |
| CBE | <span style="white-space: nowrap">BL-12V1000</span> | 230 | 12 | <span style="white-space: nowrap">12 †</span> | 1 A | 14.8 | UK wall adapter |
| China | — | 220 | 12 | <span style="white-space: nowrap">0.72</span> | 60 mA | — | Blue PCB, EI28 or EI30 style |
| Fusebox | <span style="white-space: nowrap">ABTR</span> | 220 | 8 | <span style="white-space: nowrap">8 †</span> | 1 A | — | DIN |
| Fusebox | <span style="white-space: nowrap">ABTR</span> | 220 | 12 | <span style="white-space: nowrap">8.04 †</span> | 0.67 A | — | DIN |
| Greenbrook | <span style="white-space: nowrap">DAT01A</span> | 220 | 8 | <span style="white-space: nowrap">8 †</span> | 1 A | — | Mounted |
| Greenbrook | <span style="white-space: nowrap">DAT01A</span> | 220 | 12 | <span style="white-space: nowrap">12 †</span> | 1 A | 19 | Mounted. Used for IPEM/EPEM board calibration. |
| Hammond | <span style="white-space: nowrap">166E12</span> | 115 | 12 | <span style="white-space: nowrap">1.8</span> | 150 mA | — | Leaded Chassis |
| Myrra | <span style="white-space: nowrap">44087</span> | 230 | 12 | <span style="white-space: nowrap">1.5</span> | — | 18.5 | PCB |
| Vigortronix | <span style="white-space: nowrap">VTX-121-3832-209</span> | 230 | 9 + 9 | <span style="white-space: nowrap">3.2</span> | 177 mA | — | PCB |
| Vigortronix | <span style="white-space: nowrap">VTX-121-3832-212</span> | 230 | 12 + 12 | <span style="white-space: nowrap">3.2</span> | 133 mA | — | PCB |
| Vigortronix | <span style="white-space: nowrap">VTX-121-3840-209</span> | 230 | 9 + 9 | <span style="white-space: nowrap">4</span> | 220 mA | — | PCB |
| Vigortronix | <span style="white-space: nowrap">VTX-121-3840-212</span> | 230 | 12 + 12 | <span style="white-space: nowrap">4</span> | 167 mA | — | PCB |
| Vigortronix | <span style="white-space: nowrap">VTX-126-006-412</span> | 2 × 115 | 12 + 12 | <span style="white-space: nowrap">6</span> | — | — | Chassis |
| Wenzhou WLE | — | 220 | 12 | <span style="white-space: nowrap">2</span> | — | — | PCB |
| Wenzhou WLE | <span style="white-space: nowrap">EI28×14</span> | 220 | 12 | <span style="white-space: nowrap">1</span> | — | — | PCB |
| Zettler | <span style="white-space: nowrap">BV301S09012</span> | 110 | 9 | <span style="white-space: nowrap">1.2</span> | 133 mA | 12.5 | Brown PCB |
| Zettler | <span style="white-space: nowrap">BV301S12012</span> | 230 | 9 | <span style="white-space: nowrap">1.2</span> | 133 mA | 16.6 | Brown PCB |
| Zettler | <span style="white-space: nowrap">BV302S09012</span> | 230 | 9 | <span style="white-space: nowrap">1.2</span> | 133 mA | 12.5 | Brown PCB |
| Zettler | <span style="white-space: nowrap">BV302S12012</span> | 230 | 9 | <span style="white-space: nowrap">1.2</span> | 133 mA | 16.6 | Brown PCB |
| Zettler | <span style="white-space: nowrap">BV33287</span> | 230 | 14 + 14 | <span style="white-space: nowrap">3</span> | 2 × 64 mA | — | Blue PCB |

#### Vigortronix 12 V and 9 V transformer examples for Japan and the UK/EU

These measurements are for the primary test conditions shown. OCV means open-circuit voltage.

At the 90 V, 60 Hz test point for Japan, the secondary voltage is low for voltage sensing. The 12 V transformer may still provide enough signal. Check that the board reports a stable reading at the actual supply voltage. The voltage scale is for reference and guidance only.

| Example | Measurement | 90 V, 60 Hz | 250 V, 50 Hz |
| --- | --- | ---: | ---: |
| 12 V | Magnetising current | 2.2 mA | 16.4 mA |
| 12 V | OCV, output 1 | 5.71 V | 15.77 V |
| 12 V | OCV, output 2 | 5.71 V | 15.77 V |
| 9 V | Magnetising current | 2.4 mA | 16.5 mA |
| 9 V | OCV, output 1 | 4.46 V | 12.33 V |
| 9 V | OCV, output 2 | 4.46 V | 12.33 V |

##  Single Phase

This is the typical house or office, where you have a single phase supply.

In this 'mode' the board is able to monitor three separate circuits, all on the same phase.  An example is the house, inverter and garage.

For Single phase to be correctly measured, you will need to use set the Special Single Phase jumpers.


### **Connections**

When using single phase mode, you MUST connect/ short, inputs 1, 2, and 3 together.  This then allows the same AC main Sinewave across all inputs.

A solder pad is provided on the bottom of the board which does the same thing.  Simply solder 123 together and use any AC input.

The other side of the low voltage transformer will go to the COM (common), connection.

## Split (or Dual) Phase (SPLIT PHASE)

This is a typical house or office in the USA, where two 110-115V AC supplies are brought into the premises.

For split phase to be correctly measured, you will need to fit the SPLIT PHASE jumpers.

### **Connections**

Two, low voltage transformers will be required for split phase, one on each input.

In this instance, ONLY inputs 1 and 3 are used.  This applies to both low voltage AC signal connections and current transformer inputs.

## Three Phase

This is typically for commercial or industrial use, where a full three phase supply is used.

Three phase can be:

* Three-phase three-wire (3P3W, Y or Δ)
* Three-phase four-wire (3P4W, Y0) **ATM90E36 ONLY**

In this instance, three low voltage transformers will be required, once for each phase.

### **Connections**

When using either three-phase mode, you MUST connect a separate AC input from each phase.  This means a separate transformer, one on each phase. With the common of all three transformers going to common.

This then allows an individual 120 degree AC main Sinewave on each input, which corresponds with the separate CT clamps on each input.

**Three-phase four-wire (3P4W, Y0)** **ATM90E36 ONLY**
When measuring three-phase four-wire (3P4W, Y0) circuits, you will need to use four CT Clamps.  One on each phase and one on neutral.

## Reading Errors

Should you notice errors in your reading readings, it is worth double checking the connections.

### **Import Export Wrong Way**

This is caused through the CT Clamp and AC input being 180 degrees out.

Simple reverse either the AC input(s) polarity, or turn the CT Clamp direction 180 degrees.

### **Wrong Voltage**

This can be caused by:

* AC Low Voltage Input too low (or too high).
* Ensure the formula, or Voltage Gain used for the ATM90E36 voltage reference (uGain = UgainA | 20200 Default Starting Value), is correct.