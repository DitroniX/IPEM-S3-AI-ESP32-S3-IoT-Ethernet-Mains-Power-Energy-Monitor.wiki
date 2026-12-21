# Board devices and functions

<!-- board-diagram:start -->
## Graphical board overview

[Board devices and interfaces diagram](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Interfaces-Diagram) · [Board devices and functions](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)

<a href="https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/bdd98551323bedc0110f8a167834b614faa2edaf/Datasheets%20and%20Information/Diagrams/ipem-s3-ai-Board-Devices-and-Interfaces-1.2611.104-r2.pdf?v=7509672d83cf9f45" target="_blank" rel="noopener noreferrer">Printable PDF — IPEM S3-AI — A3 landscape</a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/bdd98551323bedc0110f8a167834b614faa2edaf/Datasheets%20and%20Information/Diagrams/ipem-s3-ai-Board-Devices-and-Interfaces-1.2611.104-r2.png?v=009c7e5d94ac2cf7" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/bdd98551323bedc0110f8a167834b614faa2edaf/Datasheets%20and%20Information/Diagrams/ipem-s3-ai-Board-Devices-and-Interfaces-1.2611.104-r2.png?v=009c7e5d94ac2cf7" alt="IPEM S3-AI board devices and interfaces diagram, including the isolated PoE power path" /></a>

Open a diagram in a new tab. The browser fits it to the window; click the image there to zoom to 100%. The diagram page also provides vector artwork and the device and interface overview.
<!-- board-diagram:end -->

This reference explains what the IPEM S3-AI devices do, why they are on the board, and where to find their interface and firmware documentation.


## Hardware source and revision

The hardware inventory below was extracted from all three sheets of the latest available schematic, **revision 1.2611.104**, dated 16 December 2026. See [Schematic diagrams and PDF downloads](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Schematic-Diagrams). Check the revision of your board before using pin assignments or jumper settings. Optional external devices are listed separately.

## Main onboard devices

| Device | Purpose on the board | Communication and further detail |
| --- | --- | --- |
| ESP32-S3-WROOM-1U-N16R8 | Runs the application, reads sensors, and provides Wi-Fi and Bluetooth LE. Uses an external antenna connection. | [GPIO pin matrix](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/GPIO-Pin-Matrix) |
| ATM90E36A-AU | Metering analogue front end for phase voltage, phase and neutral current, power, energy, and related measurements. | SPI; [interfaces and measurements](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Interfaces-and-Measurements), [register reference](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-Registers), [firmware example values](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values) |
| ADS1115 | Four-channel, 16-bit ADC for the supply-voltage monitor and auxiliary analogue inputs. Input scaling depends on the connected divider and jumper configuration. | I2C **0x49**; [I2C bus](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/I2C), [jumper configurations](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Jumper-Configurations) |
| TMP102 | Measures temperature at the PCB sensor location and provides an alert output. Its reading is not automatically ambient air temperature. | I2C **0x4A**; [TMP102 temperature sensor](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/TMP102-Temperature-Sensor) |
| DS3231SN | Real-time clock with a separate backup-battery connection for timekeeping. | I2C **0x68**; [DS3231SN RTC](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/DS3231SN-RTC) |
| P24C64C | 64-Kbit EEPROM (8,192 bytes) for persistent parameters or application data. Firmware refers to the compatible 24LC64-style interface. | I2C **0x50**; [24C64 EEPROM](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/24C64-EEPROM) |
| W5500 | Ethernet controller connected through the RJ45 magnetics; provides wired networking independently of Wi-Fi. | SPI; [GPIO pin matrix](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/GPIO-Pin-Matrix), [PoE](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/PoE-(Power-over-Ethernet)) |
| CS48520AD | RS-485 line transceiver for serial applications such as Modbus or DMX. The transceiver alone does not implement either protocol. | UART and direction-enable GPIO; [interfaces and measurements](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Interfaces-and-Measurements) |
| CH343P | USB-to-UART bridge for programming and serial monitoring; the host computer may require its USB driver. | USB and UART; [Arduino IDE](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Arduino-IDE) |
| PC817C | Optocoupled output driven from the shared OPTO/PWM GPIO. Jumper settings determine how the external terminals are used. | GPIO/PWM; [expansion ports](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Expansion-Ports-and-Pinouts), [OneWire alternative](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/OneWire) |
| WS2812B | Addressable RGB status indicator controlled by firmware. | LED data GPIO; [GPIO pin matrix](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/GPIO-Pin-Matrix) |
| MicroSD socket | Removable storage for application logging or files when a card is fitted. Shares the ATM SPI signals with a separate chip-select. | SPI; [GPIO pin matrix](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/GPIO-Pin-Matrix) |

## Supporting circuitry

These parts are important to board operation but do not each require an Arduino library.

| Device or circuit | Function |
| --- | --- |
| Si3402-B PoE controller | Powered-device interface and isolated converter control for the Ethernet power input. |
| VO618A optocoupler and TLV431 reference | Feedback across the isolated PoE converter boundary. |
| AP63203 regulator | Generates the main 3.3 V supply from the board power input. |
| LM2775DSGR charge-pump converter | Generates the 5 V rail used by the RGB and external expansion circuitry. |
| UMH3N transistor pair | Supports automatic reset and boot-mode selection through the USB-UART interface. |
| HR873168AE RJ45 assembly, magnetics, protection, and status LEDs | Ethernet connection, coupling, and link/activity indication. |

## Optional external devices

- **DS18B20 temperature probe:** a powered OneWire fixture is supported by the Bring-Up Test. It is not an onboard sensor. See [OneWire setup](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/OneWire).
- **I2C OLED or control-panel devices:** expansion options, rather than devices fitted to every board. See [expansion ports and pinouts](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Expansion-Ports-and-Pinouts).
- **CT clamps and Rogowski coils:** external current sensors feeding the ATM90E36A input circuits. See [CT clamps](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) and [Rogowski coils](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils).

## Libraries and firmware drivers

The hardware list does not mean that every example exercises every device. The mapping below is specific to the [S3 Bring-Up Test project](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/tree/main/Code/PlatformIO/IPEM%20S3-AI%20ESP32-S3%20Bring%20Up%20Test). Its [PlatformIO configuration](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Code/PlatformIO/IPEM%20S3-AI%20ESP32-S3%20Bring%20Up%20Test/platformio.ini) is the source for declared dependency versions.

| Device or feature | Driver used by the Bring-Up Test | Where it comes from |
| --- | --- | --- |
| ADS1115 | ADS1115_WE, version 1.5.8 | PlatformIO dependency `wollewald/ADS1115_WE` |
| TMP102 | SparkFunTMP102, version constraint ^1.1.2 | PlatformIO dependency `sparkfun/SparkFun TMP102 Breakout` |
| RGB status LED | Adafruit_NeoPixel, version constraint ^1.15.5 | PlatformIO dependency `adafruit/Adafruit NeoPixel` |
| Optional OLED | GyverOLED, version constraint ^1.6.4 | PlatformIO dependency `gyverlibs/GyverOLED` |
| ATM90E36A | ATM90E36A.h / ATM90E36A.cpp | Driver supplied inside the project; uses the framework SPI interface |
| DS3231SN and EEPROM | Register and memory reads in SensorTests.cpp | Project code using the framework Wire interface; no separate RTC or EEPROM library is required by this test |
| W5500 | ETH.h and SPI.h | ESP32 Arduino framework; tested in EthernetTest.cpp |
| MicroSD | SD.h and SPI.h | ESP32 Arduino framework; tested in FixtureTests.cpp |
| Optional DS18B20 | OneWire timing and transaction routines in FixtureTests.cpp | Project implementation; no separate OneWire dependency is declared |

The configuration also declares **LiteLED ^3.2.0**. A declared dependency is not evidence that every device uses it; the reviewed Hardware.h selects Adafruit_NeoPixel for the RGB interface. Other projects can use different libraries or only a subset of the hardware. RS-485 application protocols likewise require their own implementation or suitable protocol library.

## Power, current, and sleep information

This section can be extended with expandable device details as the power investigation progresses. For each device, record the supported operating modes, how the board wiring permits those modes to be selected, and the firmware actions needed to enter and leave them.

Current figures must identify their supply voltage, mode, and source. Datasheet typical or maximum device current is different from measured whole-board consumption. No unverified current figures or board-wide sleep claims are made here. In particular, putting the ESP32 to sleep does not by itself remove power from the other devices or the PoE circuitry.


## Configuration graphics

<a href="https://raw.githubusercontent.com/wiki/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/IPEM-S3AI-Main-Device-Topology.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/wiki/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/IPEM-S3AI-Main-Device-Topology.png" alt="IPEM S3-AI Main Device Topology" width="2000" /></a>



## Related illustrated guides

- [DS3231SN RTC and Battery](https://docs.ditronix.net/projects/ipem-s3-ai/DS3231SN-RTC)
