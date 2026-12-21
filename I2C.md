# I2C

[Back to Expansion Ports and Pinouts](https://docs.ditronix.net/projects/ipem-s3-ai/Expansion-Ports-and-Pinouts)

The S3 I2C bus connects its onboard sensors, EEPROM and RTC, and is available on the 12-way J3 expansion header.

## Expansion connections

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-12-Way-Expansion-Header-Pinout.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-12-Way-Expansion-Header-Pinout.png" alt="12-way expansion header with I2C pins" width="2000" /></a>

| J3 pin | Signal | ESP32-S3 GPIO |
|---:|---|---:|
| 5 | SCL | 9 |
| 6 | SDA | 8 |
| 2 | +3V3 | Supply |
| 1 or 12 | GND | Common |

Use 3V3-compatible bus signals and match the accessory's supply requirements. The presence of +5V_ISO elsewhere on J3 does not make SDA/SCL 5V-tolerant. Check external pull-ups and address conflicts before attaching additional devices.

## Onboard device addresses

The following are seven-bit addresses for the documented S3 configuration, not eight-bit read/write address bytes.

| Device | Address | Purpose |
|---|---|---|
| ADS1115 | 0x49 | ADC |
| TMP102 | 0x4A | Board temperature |
| P24C64C EEPROM | 0x50 | Persistent storage |
| DS3231SN | 0x68 | Real-time clock |

An external OLED may commonly appear at 0x3C, but it is not implied to be fitted to the S3. Treat any other scan response as a device to identify against the attached hardware; do not assume every address in an example scan is an onboard device. A scan confirms acknowledgement, not correct sensor readings.

## Related interfaces

The 6-way J5 connector is SPI, not I2C. See the [SPI guide](https://docs.ditronix.net/projects/ipem-s3-ai/SPI) and [detailed expansion header pinouts](https://docs.ditronix.net/projects/ipem-s3-ai/Expansion-Header).

[Board devices and functions](https://docs.ditronix.net/projects/ipem-s3-ai/Board-Devices-and-Functions) · [GPIO pin matrix](https://docs.ditronix.net/projects/ipem-s3-ai/GPIO-Pin-Matrix)

## Related illustrated guides

- [6-Way SPI Expansion Header Pinout](https://docs.ditronix.net/projects/ipem-s3-ai/Expansion-Header)
