# Expansion Ports and Pinouts

IPEM S3-AI has two JST SH 1.0 mm expansion headers: **J3, 12-way**, for power, I2C, GPIO, USB data and control; and **J5, 6-way**, for the metering SPI bus. This page is the common starting point for their wiring and related interface guides.

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-Board-Ports-and-Expansion.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-Board-Ports-and-Expansion.png" alt="Board ports and expansion locations" width="2000" /></a>

## Interface guides

- [Expansion Header](https://docs.ditronix.net/projects/ipem-s3-ai/Expansion-Header): dedicated connector graphics, pin orientation and mating parts.
- [I2C](https://docs.ditronix.net/projects/ipem-s3-ai/I2C): SDA/SCL connections and device addresses.
- [SPI](https://docs.ditronix.net/projects/ipem-s3-ai/SPI): Ethernet versus metering SPI buses and chip-select assignments.

## J3 - 12-way expansion

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-12-Way-Expansion-Header-Pinout.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-12-Way-Expansion-Header-Pinout.png" alt="12-way expansion header pinout" width="2000" /></a>

The graphic follows the supplied **PCB top view, with pin 1 on the right**. A view into a cable housing may be mirrored; identify pin 1 and verify continuity before connecting a harness.

| Pin | Net/function | Connection on S3 |
|---:|---|---|
| 1 | GND | Signal/power common |
| 2 | +3V3 | 3.3 V supply |
| 3 | +5V_ISO | Board net named +5V_ISO; not a 5V-tolerant GPIO |
| 4 | GPIO2 | General-purpose signal / board LED net |
| 5 | SCL | I2C clock, GPIO9 |
| 6 | SDA | I2C data, GPIO8 |
| 7 | /PGM | GPIO0 programming/boot control |
| 8 | /ESP_RST | ESP32 reset/enable control net |
| 9 | LED_RGB | RGB control, GPIO48 |
| 10 | USB D- | USB data negative |
| 11 | USB D+ | USB data positive |
| 12 | GND | Signal/power common |

There are twelve signal contacts. The connector's mechanical hold-down pads are not extra signal pins. The board logic is 3V3; the 5V supply pin does not permit 5V on GPIO, SDA or SCL. USB data is not a UART TX/RX pair.

## J5 - 6-way SPI expansion

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-6-Way-SPI-Expansion-Header-Pinout.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-6-Way-SPI-Expansion-Header-Pinout.png" alt="6-way SPI expansion header pinout" width="2000" /></a>

This graphic also follows the **PCB top view, pin 1 on the right**. J5 shares the metering SPI bus; it is not the W5500 Ethernet bus.

| Pin | Net/function | ESP32-S3 GPIO |
|---:|---|---:|
| 1 | GND | Common |
| 2 | EXT_CS | 3 |
| 3 | ATM_SCLK | 7 |
| 4 | ATM_MISO | 5 |
| 5 | ATM_MOSI | 6 |
| 6 | +3V3 | Supply |

Coordinate chip selects for the metering IC, MicroSD and external accessory. Normal metering uses the ESP32 as SPI master; ATM90E36A DMA mode changes the metering bus roles and needs compatible firmware. Do not attach a competing active SPI master.

## JST SH connector parts

Both connectors use the **JST SH family, 1.0 mm pitch**. Board headers and cable housings are different parts.

| Port | PCB header | Mating cable housing | Handling-tab alternative | Crimp contact |
|---|---|---|---|---|
| J3, 12-way | BM12B-SRSS-TB(LF)(SN) | SHR-12V-S | SHR-12V-S-B | SSH-003T-P0.2-H |
| J5, 6-way SPI | BM06B-SRSS-TB(LF)(SN) | SHR-06V-S | SHR-06V-S-B | SSH-003T-P0.2-H |

JST's listed 12-way header includes the **B** in BM12B. The -B housing alternative adds handling protrusions. The housings need matching contacts or a correctly assembled harness; a bare housing is not a complete wired plug.

Connector reference: [JST SH catalogue](https://www.jst-mfg.com/product/pdf/eng/eSH.pdf) and [JST SH product series](https://www.jst-mfg.com/product/index.php?lang=en&series=231).
## Before connecting

- Disconnect power before fitting a harness.
- Verify the pin-1 marker and cable continuity; do not assume a cable-to-cable drawing uses the same viewing direction as the PCB.
- Match power and logic voltages. The net name +5V_ISO does not, by itself, describe galvanic isolation of the complete expansion connector.
- Follow the accessory's firmware and power requirements. Keep the metering SPI bus coordinated with other attached devices.

[GPIO pin matrix](https://docs.ditronix.net/projects/ipem-s3-ai/GPIO-Pin-Matrix) · [Board devices and functions](https://docs.ditronix.net/projects/ipem-s3-ai/Board-Devices-and-Functions) · [Schematic diagrams](https://docs.ditronix.net/projects/ipem-s3-ai/Schematic-Diagrams)

## Related illustrated guides

- [DS3231SN RTC and Battery](https://docs.ditronix.net/projects/ipem-s3-ai/DS3231SN-RTC)


## Expansion header locations on the board

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-Expansion-Header-Locations.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-Expansion-Header-Locations.png" alt="J3 and J5 locations with pin 1 marked" width="2000" /></a>

Both red pin-one markers identify the GND end in the board's component-side view. See the separate numbered pinouts for signal assignments.
