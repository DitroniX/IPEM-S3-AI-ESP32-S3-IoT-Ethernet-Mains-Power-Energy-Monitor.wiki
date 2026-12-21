[Project documentation](https://ditronix.github.io/projects/ipem-s3-ai/) · [Hardware specifications](#hardware-specifications)

This page covers the IPEM S3-AI board interfaces and the measurements available from its ATM90E36A meter.

## OneWire and the OPTO/PWM connector

Rev 1.2611.104 supports a powered DS18B20 on GPIO39 (OPTO_PWM). OneWire and the opto/PWM output share the pin. Configure it for the mode in use.

- Open **OPTO GND** (JP35). Connect probe ground separately to board GND.
- Set **JP3 to 1+2** for 3.3 V on OUT2 and **JP2 to 1+2** for GPIO39 data on OUT1.
- Fit a **1 kΩ to 2.2 kΩ** pull-up between 3.3 V and GP39 data. Check that GP39 idles high with the probe connected.

[Bring-Up Test fixture instructions](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/tree/main/Code/PlatformIO/IPEM%20S3-AI%20ESP32-S3%20Bring%20Up%20Test) · [Jumper configurations](https://ditronix.github.io/projects/ipem-s3-ai/Jumper-Configurations.html) · [GPIO pin matrix](https://ditronix.github.io/projects/ipem-s3-ai/GPIO-Pin-Matrix.html)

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

## Hardware specifications

Production board revision 1.2611.104.

 - **Espressif ESP32-S3-WROOM-1U-N16R8**
	 - Xtensa® dual-core 32-bit LX7 microprocessor (Clock frequency up to 240 MHz)
	 - ESP32-S3-WROOM-1U-N16R8
	 - Edge AI and AIoT Computing Applications
	 - Dedicated vector instructions designed to accelerate neural network (NN)
	 - 16 MB Quad SPI Flash and 8 MB PSRAM (Pseudo Static RAM)
	 - 512 KB SRAM and 384 KB ROM
	 - 2.4 GHz Wi-Fi (802.11 b/g/n up to 150 Mbps), Bluetooth®  and Bluetooth 5 Low Energy (LE), with long-range support
	 - AI Acceleration vector instructions that accelerate neural network computing and signal processing workloads
	 - Ultra-Low Power (ULP) Co-processor allows the module to remain in deep sleep while performing simple tasks, preserving battery life

 - **Microchip ATM90E36A**
	 - High-performance poly-phase energy metering
	 - Wide Dynamic Range 6000:1
	 - Supports 3-phase 4-wire, 3-phase 3-wire, 2-phase, split-phase systems and singles phases
	 - High Accuracy Measuring active energy to within ±0.1% and reactive energy to ±0.2%

 - **Ethernet (on Dedicated SPI Port)**
	 -   W5500 - Ethernet Controller with Full TCP/IP Stack
	 -   SI3402 - Isolated IEEE 802.3af Type 1 PoE

 - **RS-485 / DMX / MODBUS**
	 - CS48520AD - High-speed, half-duplex RS-485
	 - For local data gathering and interfacing
	 - For connection to other site equipment and sensors

 - **Real Time Clock**
	 - DS3231SN - Accurate RTC (with optional Battery Backup)

 - **MicroSD**
	 - On-board MicroSD Holder (Board Underside)

 - **OPTO Output**
	 - Galvanically Isolated Output

 - **OneWire**
   - Powered DS18B20 support on GPIO39 (OPTO_PWM) with jumper selection and an external pull-up.
   - See the [OneWire setup](https://ditronix.github.io/projects/ipem-s3-ai/Interfaces-and-Measurements.html#onewire-and-the-optopwm-connector) for wiring and jumper settings.

 - **I²C peripherals**
   - TMP102 board temperature sensor and 24C64 EEPROM, alongside the ADS1115 and DS3231SN.
   - OLED connection on GP8 (SDA) and GP9 (SCL) for a compatible optional display.

 - **ADS1115**
	 - DC Voltage Sensing
	 - Jumper-selectable 0–3.3 V analog input or 5–75 V DC sensing on ADC3

 - **Board Power**
	 - USB C 5V
	 - DC Input 5-20V
	 - AC Input 8–19 V RMS
	 - PoE 37–57 V DC operating range

 - **DIN Mountable**
	 - External Interface (12W)
	 - SPI Interface (6W)

## Related wiki pages

- [AC mains voltage sense input](https://ditronix.github.io/projects/ipem-s3-ai/AC-Mains-Voltage-Sense-Input.html)
- [AC current and power monitoring](https://ditronix.github.io/projects/ipem-s3-ai/AC-Current-and-Power-Monitoring.html)
- [ATM90E36A registers](https://ditronix.github.io/projects/ipem-s3-ai/ATM90E36A-Registers.html)
- [Expansion ports and pinouts](https://ditronix.github.io/projects/ipem-s3-ai/Expansion-Ports-and-Pinouts.html)
- [I²C](https://ditronix.github.io/projects/ipem-s3-ai/I2C.html)
- [Power over Ethernet](https://ditronix.github.io/projects/ipem-s3-ai/PoE-(Power-over-Ethernet).html)

[DitroniX Home Assistant and ESPHome documentation](https://ditronix.github.io/projects/home-assistant/)

## Related board reference

[Board devices and functions](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) explains the fitted devices, their purpose, interfaces, and relevant firmware drivers.


## Configuration graphics

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-ADC-Input-Selection.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-ADC-Input-Selection.png" alt="IPEM S3-AI ADC Input Selection" width="2000" /></a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-Board-Ports-and-Expansion.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-Board-Ports-and-Expansion.png" alt="IPEM S3-AI Board Ports and Expansion" width="2000" /></a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-DMX-Lighting-Control.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-DMX-Lighting-Control.png" alt="IPEM S3-AI DMX Lighting Control" width="2000" /></a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-OneWire-Baseline.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-OneWire-Baseline.png" alt="IPEM S3-AI OneWire Baseline" width="2000" /></a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-OneWire-Probe-Wiring.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-OneWire-Probe-Wiring.png" alt="IPEM S3-AI OneWire Probe Wiring" width="2000" /></a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-OPTO-and-PWM-Options.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-OPTO-and-PWM-Options.png" alt="IPEM S3-AI OPTO and PWM Options" width="2000" /></a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-RS485-End-of-Line.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-RS485-End-of-Line.png" alt="IPEM S3-AI RS485 End of Line" width="2000" /></a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-Terminal-Block-Overview.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-Terminal-Block-Overview.png" alt="IPEM S3-AI Terminal Block Overview" width="2000" /></a>
