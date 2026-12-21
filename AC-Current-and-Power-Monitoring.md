AC Mains Current on the **IPEM S3-AI**, is safely monitored using an inductive non-direct connection method.

## Current Measurement and Cables

AC Current measurement is provided via CT Current Clamps, Current Transformers, or Rogowski Coils.  This electrical 'signal' is then passed to the ATM90E36, via a cable.

The ATM90E36 has seven ADC's which are analogue to digital convertors.  These convert the analogue signals into digital signals which the ATM chip can then process and produce meaningful information.

* Four ADC's for AC current (Current 1, 2, 3 and N)
* Three ADC's for AC voltage (Voltage 1, 2 and 3).

![ATM90E36 has seven ADC's](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Documents/Diagrams/ATM90E36A%20Block%20Diagram.png)

### CT clamps and Rogowski coils

The S3-AI can measure AC current with either sensor type. Current-output CT clamps use the board's burden to turn their secondary current into a voltage. A raw Rogowski coil produces a voltage proportional to the rate of change of current and requires integration.

- [AC Current and Power - CT Clamps](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) covers current- and voltage-output clamps, low- and high-current ranges, jumper wiring, firmware gain settings and the clipping bench test.
- [AC Current and Power - Rogowski Coils](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils) covers rigid and flexible coils, the burden bypass, cabling and ATM90E36A firmware setup.

For bring-up calibration and build examples, see [ATM90E36A firmware example values](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values).

### Deriving Power

The S3-AI samples current and voltage for the same phase. The ATM90E36A uses both waveforms to calculate active and apparent power and sends the measurements to the ESP32-S3 over SPI.

Apparent power is RMS voltage multiplied by RMS current. For example, 240 V × 0.5 A gives 120 VA. At unity power factor this corresponds to 120 W of active power. [AC mains voltage sense input](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Mains-Voltage-Sense-Input)

### Phasing

When measuring AC. we are looking at an Alternating Current.  So we must ensure that the same 'phase' of AC is measured in both Voltage and Current.   If not, then the resulting power direction flow, could be 180 degrees out.

If you find that import and export values are the wrong way, simply either reverse (rotate), the CT clamp(s), or reverse the AC input to the board.

The same applies to when measuring split, or three phase supplies.   You need to measure BOTH the current and voltages on EACH phase.  So that the align with each other.

![Sinewave Plot](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Documents/Diagrams/AC%20Three%20Phase%20Sinewave%20Plot.jpg)


## Configuration graphics

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-CT-and-Rogowski-Selection.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-CT-and-Rogowski-Selection.png" alt="IPEM S3-AI CT and Rogowski Selection" width="2000" /></a>
