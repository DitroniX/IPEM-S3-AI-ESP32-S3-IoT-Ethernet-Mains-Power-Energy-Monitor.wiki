[Project README](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/README.md) · [Hardware specifications](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/README.md#hardware-specifications)

This page covers the IPEM S3-AI board interfaces and the measurements available from its ATM90E36A meter.

## OneWire and the OPTO/PWM connector

Rev 1.2611.104 supports a powered DS18B20 on GPIO39 (OPTO_PWM). OneWire and the opto/PWM output share the pin. Configure it for the mode in use.

- Open **OPTO GND** (JP35). Connect probe ground separately to board GND.
- Set **JP3 to 1+2** for 3.3 V on OUT2 and **JP2 to 1+2** for GPIO39 data on OUT1.
- Fit a **1 kΩ to 2.2 kΩ** pull-up between 3.3 V and GP39 data. Check that GP39 idles high with the probe connected.

[Bring-Up Test fixture instructions](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/tree/main/Code/PlatformIO/IPEM%20S3-AI%20ESP32-S3%20Bring%20Up%20Test) · [Jumper configurations](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Jumper-Configurations) · [GPIO pin matrix](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/GPIO-Pin-Matrix)

## RS-485

To interfacing to other Smart Meters, Devices and Smart Batteries which have an RS-485 MODBUS interface, the  **IPEM S3-AI**  includes a standard industry interface which allows you to collect, or control, other devices on the RS-485 bus.

This RS-485 interface could also be used to control local CCTV on remote installations, or even send data from the  **IPEM S3-AI**  board over a single twisted pair, up to around 1,200 meters (4,000 feet), in distance. Ideal for farms and remote installations.

## Calibration

The ATM90 series of monitor devices are proven for accuracy. The  **IPEM S3-AI**  core is the  [**ATM90E36A**](https://www.microchip.com/en-us/product/atm90e36a)  which is used around the world in power monitoring instruments that also need to measure voltage, current, THD, DFT and mean power.

Check voltage and current readings against a known reference and adjust calibration for the installed voltage transformer and CT clamps as needed.

As the  **IPEM S3-AI**  board only safely sample the AC via a low voltage transformer, you are able to monitor varying AC (RMS) voltage mains around the World, such as:

-   USA and Canada which typically is 120 V or 230 V @ 60 Hz
    -   With ranges around 114 V to 126 V
-   Europe and UK which typically is 230 V @ 50 Hz
    -   With ranges around 216 V to 253 V
-   Japan which typically is 100 V @ 50 Hz or 60 Hz
    -   Eastern Japan is 50 Hz, and Western Japan is 60 Hz
-   Should you wish to know more, see this  [Wiki](https://en.wikipedia.org/wiki/Mains_electricity_by_country)

## CT Clamps and Rogowski Current Transformer

**IPEM S3-AI**  was designed primarily for the standard CT clamp such as the YHDC SCT-013 100A-50mA. Inputs for each channel 1, 2, 3, plus N are via Terminal Block Connectors.

You can also use Rogowski Current Transformers on any inputs. Each input is configurable using a jumper.

## Mains Monitoring

All my boards are designed to be safe and easy to use - with NO live working, mains electricity parts or dangerous exposed high voltages.

The  **IPEM S3-AI**  uses only low voltage 12 V AC such as from a bell transformer and clip on CT Clamps.

### Electrical Circuit Types

The  **IPEM S3-AI**  is capable of monitoring a number of variations in energy monitoring systems such as:

-   Accurately monitors  _both_  Import and Export
-   Single phase (Home, Office etc.)
-   Multiple Single Phases. (Different circuits or home/office rings, Inverters etc.)
-   Dual Phase (2 x Live -Typically for USA. i.e. 2 x 110V)
-   Three Phase Star (3 x Live and 1 x Neutral)
-   Three Phase Delta (3 x Live)

## Data Output

Data provided from the  **IPEM S3-AI**  can be extrapolated through your code in any way you wish, in order to easily integrate with your IoT Home Automation system, or Solar Installation monitor.

Using the powerful ESP32-S3, you are also able to take advantage of AI features included with dual Xtensa LX7 cores, vector acceleration, and extensive PSRAM/Flash support.

All software and code is open source, community based and allows you to develop and integrate as you wish.

The main process typically used for publishing data (internally or externally), is via MQTT, or you could use other direct publishing routes such as to Domoticz, Zabbix or Home Assistant.

### Data from the ATM90E36 includes:

-   Mains RMS Voltage (each phase)
-   Mains Frequency (each phase)
-   Import and Export Values
    -   Mains RMS Current
    -   Calculated RMS Power
    -   Active Power (Absorbed or Used by the Load)
    -   Calculated Total Active Power
    -   Re-Active Power
    -   Calculated Total Reactive Power
    -   Apparent Power (Total Amount of Power Flowing from Source to Load)
    -   Calculated Total Apparent Power
    -   Fundamental Power
    -   Harmonic Power
    -   Power Factor
    -   Phase Angle

## Related wiki pages

- [AC mains voltage sense input](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Mains-Voltage-Sense-Input)
- [AC current and power monitoring](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power-Monitoring)
- [ATM90E36A registers](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-Registers)
- [Expansion ports and pinouts](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Expansion-Ports-and-Pinouts)
- [I²C](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/I2C)
- [Power over Ethernet](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/PoE-(Power-over-Ethernet))
