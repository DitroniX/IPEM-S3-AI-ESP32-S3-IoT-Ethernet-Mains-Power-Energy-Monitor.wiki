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

![](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Documents/Diagrams/AC%20Three%20Phase%20Sinewave%20Plot.jpg)

### **AC Voltage**

The AC input voltage needs to be roughly 8V to 12V, with a maximum of around 20V RMS.

* If the input is too low, the AC waveform can get noisy and not get detected correctly leading to erratic voltage readings.
* If the input is too high, the AC waveform can get noisy or distorted and not get detected correctly leading to erratic voltage readings.

### **Transformers**

See [AC Mains Voltage Transformers](AC-Mains-Voltage-Transformers) for transformer examples, VA calculations and voltage measurements.

#### Transformer connection diagram

![IPEM S3-AI transformer connection diagram](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Documents/Diagrams/IPEM%20S3-AI%20AC%20Input.png)

[Transformer Connections PDF](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Documents/Diagrams/IPEM%20S3-AI%20AC%20Input.pdf)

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

## Configuration graphics

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-AC-Voltage-Inputs.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-AC-Voltage-Inputs.png" alt="IPEM S3-AI AC Voltage Inputs" width="2000" /></a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-Single-Phase-Baseline.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-Single-Phase-Baseline.png" alt="IPEM S3-AI Single Phase Baseline" width="2000" /></a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/bf2b2cb002c0d7e3d95cfc8c92d6bb48fe29b989/Documents/Jumpers/IPEM-S3AI-Split-Phase-Baseline.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/bf2b2cb002c0d7e3d95cfc8c92d6bb48fe29b989/Documents/Jumpers/IPEM-S3AI-Split-Phase-Baseline.png" alt="IPEM S3-AI Split Phase Baseline" width="2000" /></a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-Three-Phase-Baseline.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-Three-Phase-Baseline.png" alt="IPEM S3-AI Three Phase Baseline" width="2000" /></a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-Three-Phase-Plus-Neutral.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-Three-Phase-Plus-Neutral.png" alt="IPEM S3-AI Three Phase Plus Neutral" width="2000" /></a>
