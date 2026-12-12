[Back to AC Current and Power Monitoring](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power-Monitoring)

### Rogowski Coils

Unlike most CT Clamps, which are effectively transformers, Rogowski Coils are open air-cored loops.

Rogowski Coils directly produce a voltage proportional to the rate of change of the primary current.  This is known as *di/dt*.

#### Atmel reference design check

On S3-AI Eagle schematic **1.2609.102.140**, the Rogowski jumper path bypasses the CT burden and matches Atmel’s two-stage current-input filter for a raw Rogowski coil. Each ADC input leg has **two stages**, each with a **1 kΩ** series resistor and an **18 nF** capacitor to ground.

Atmel lists the **Pulse PA3202NL** as its reference coil. This check applies to the reviewed schematic revision. The fitted values on production revision **1.2611.104** were unavailable for verification. [Atmel Rogowski schematic, p. 6](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46104-SE-M90E36A-ApplicationNote.pdf#page=6) · [Circuit description, p. 7](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46104-SE-M90E36A-ApplicationNote.pdf#page=7)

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

## ATM90E36A firmware example values

### 100 A / 50 mA CT calibration reference

The production **1.2611.104** bring-up project uses the YHDC SCT-013-000 **100 A / 50 mA** current-output clamp as its CT calibration reference. These are the example values in `include/BoardConfig.h`.

| Setting | 100 A / 50 mA reference value |
| --- | --- |
| `LineFreq` → `MMode0` | `389` (`0x0185`), 50 Hz, with the integrator disabled |
| `PGAGain` → `MMode1` | `0x5555`, 2× analogue PGA for each ADC channel and 2× digital PGA for the current channels |
| `CurrentGainCT1`, `CurrentGainCT2`, `CurrentGainCT3`, `CurrentGainCTN` | `33500` each |
| `VoltageGain1`, `VoltageGain2`, `VoltageGain3` | `20200` each |
| Fixture options | `ATM_SINGLE_PHASE = true`, `ATM_SPLIT_PHASE = false` |

[Bring-up firmware example](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/25e184abff24db21eecc64bf56d55f4e70b5af52/Code/PlatformIO/IPEM%20S3-AI%20ESP32-S3%20Bring%20Up%20Test/include/BoardConfig.h#L11-L24)

### Raw Rogowski coil example

Use the Rogowski jumper position to select the path without the CT burden. For a raw coil, enable the IC integrator using `MMode0.didtEn` (bit 10). Starting with the 50 Hz reference word, setting only that bit changes **`0x0185` to `0x0585`**. This is a register example. Set the other fields to match the wiring and frequency in use.

The ATM90E36A integrator enable is a shared setting. A conventional CT or a coil with an external integrator already delivers a signal proportional to current. Leave the IC integrator off for those signals. Check the signal processing before mixing raw coils and conventional CTs on the same IC.

Start the gain selection from the coil's output sensitivity and the largest expected current, including waveform peaks. Choose the analogue gain with enough headroom, then calibrate the coil against a known current. The CT fixture's `33500` values are a reference for the 100 A / 50 mA test. A Rogowski coil needs its own calibrated values. [ATM90E36A metering method and gain fields](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=58)

### Gain limits and register values

| Control | Supported values | S3-AI reference setting |
| --- | --- | --- |
| Analogue PGA per ADC channel | **1× minimum**, 2×, **4× maximum** (field codes 00, 01, 10) | 2× |
| Digital PGA for all four current channels | **1× minimum**, 2×, 4×, **8× maximum** (field codes 00, 01, 10, 11) | 2× |
| Current RMS calibration (`IgainA/B/C/N`) | Firmware fields are unsigned 16-bit, **0–65,535** (`0x0000–0xFFFF`) | 33,500 (`0x82DC`) per channel. IC power-on value is 30,000 (`0x7530`). |

At 1×, 2× and 4× analogue PGA, the ADC differential input ceilings are **720, 360 and 180 mV RMS**, respectively. Digital gain occurs after conversion. It cannot recover analogue headroom. The `Igain` range is the field's numeric capacity. Choose the working value by calibration within the linear range. [ATM90E36A datasheet, configuration and electrical specifications](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=59)

For the jumper trace and voltage-output clamp bench test, see [AC Current and Power - CT Clamps](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps#rogowski-jumper-and-firmware-settings).
