[Back to AC Current and Power Monitoring](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power-Monitoring)

### Rogowski Coils

Unlike most CT Clamps, which are effectively transformers, Rogowski Coils are open air-cored loops.

Rogowski Coils directly produce a voltage proportional to the rate of change of the primary current.  This is known as *di/dt*.

#### Atmel reference design check

The IPEM S3-AI and other IPEM/EPEM boards with raw Rogowski support use the Atmel reference approach. On the S3-AI, the Rogowski jumper path bypasses the CT burden and matches Atmel’s two-stage current-input filter for a raw Rogowski coil. Each ADC input leg has **two stages**, each with a **1 kΩ** series resistor and an **18 nF** capacitor to ground.

Atmel lists the **Pulse PA3202NL** as its reference coil. The production BOM lists the same values for these components. [Atmel Rogowski schematic, p. 6](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46104-SE-M90E36A-ApplicationNote.pdf#page=6) · [Circuit description, p. 7](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46104-SE-M90E36A-ApplicationNote.pdf#page=7)

#### Ratings

The open-loop nature of Rogowski coils makes them more prone to electromagnetic interference, potentially affecting measurement accuracy.

The open-loop nature of Rogowski coils, and lack of magnetic core, also means they do not saturate at high currents (unlike CT clamps).  This makes them ideal for very high current monitoring and fault monitoring.

Flexible Rogowski coils have very low internal resistance and the voltage output is low level.  For this reason, no Burden resistors are used and the ATM90E36 ADC directly measures the Rogowski voltage.

#### Cables

Rogowski coil cables are typically up to around 5 metres.

It is possible to extend the cables, using shielded twisted pair cables and ideally using low resistance, butt splice, inline, connectors.

Cable lengths up to around 50 metres are shown but this depends on the installation.

### Through-hole Rogowski coil (PA3202NL)

These allow for the cable to pass through the center hole. As such, installation is not as easy as the clip on CT clamps. However, they are smaller and should fit inside the consumer unit, so on separate circuits.

The Pulse PA3202NL is a rigid Rogowski sensor. Its output is proportional to the rate of change of current.

[PA3202NL Datasheet](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/PA320xNL_Series_DS.pdf)

![PA3202NL](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/PA3202NL%20Transformer%20Pulse%20Electronics.jpg)

### Flexible Rogowski coil

These flexible current transformers are generally used for high current measuring and are not that ideal for typical domestic or offices etc. due to the size.

Rogowski Current Transformers are non-invasive current sensing and are suitable for whole-building, industrial, multi-circuit, or solar monitoring.

![Rogowski](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Rogowski%20Current%20Transofrmer%20Coil.jpg)

## Firmware settings

See [ATM90E36A firmware example values](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values) for the CT calibration reference, gain limits, and the [raw Rogowski coil example](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values#raw-rogowski-coil-example).

For the jumper trace and voltage-output clamp bench test, see [AC Current and Power - CT Clamps](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps#rogowski-jumper-and-firmware-settings).
