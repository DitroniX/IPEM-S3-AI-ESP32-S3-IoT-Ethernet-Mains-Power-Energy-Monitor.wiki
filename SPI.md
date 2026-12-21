# SPI

[Back to Expansion Ports and Pinouts](https://docs.ditronix.net/projects/ipem-s3-ai/Expansion-Ports-and-Pinouts)

IPEM S3-AI routes **two separate SPI buses**: one to W5500 Ethernet and one shared by the ATM90E36A, MicroSD and the external J5 header. Their pin assignments are not interchangeable.

## Ethernet and metering SPI comparison

| Signal / connection | Ethernet SPI | Metering / MicroSD / expansion SPI |
|---|---|---|
| Main device | W5500 | ATM90E36A |
| MOSI | ETH_MOSI: GPIO11 | ATM_MOSI: GPIO6 |
| MISO | ETH_MISO: GPIO13 | ATM_MISO: GPIO5 |
| SCLK | ETH_SCLK: GPIO12 | ATM_SCLK: GPIO7 |
| Main-device chip select | /ETH_CS: GPIO10 | /ATM_CS: GPIO4 |
| Other chip selects | Separate Ethernet bus | /SD_CS: GPIO21; /EXT_CS: GPIO3 |
| Reset | /ETH_RST: GPIO15 | /ATM_RST: GPIO16 |
| Interrupts | /ETH_INT: GPIO14 | ATM_IRQ0: GPIO38; ATM_IRQ1: GPIO1 |
| External connector | Not routed to J5 | J5, 6-way JST SH |
| Normal bus roles | ESP32 master; W5500 slave | ESP32 master; selected peripheral slave |

Use the pin assignments above when configuring the chosen framework or driver. SPI host object names can differ between frameworks; the board wiring is the reference.

## J5 expansion pinout

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-6-Way-SPI-Expansion-Header-Pinout.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-6-Way-SPI-Expansion-Header-Pinout.png" alt="6-way metering SPI expansion header" width="2000" /></a>

| Pin | Signal | ESP32-S3 GPIO |
|---:|---|---:|
| 1 | GND | Common |
| 2 | EXT_CS | 3 |
| 3 | ATM_SCLK | 7 |
| 4 | ATM_MISO | 5 |
| 5 | ATM_MOSI | 6 |
| 6 | +3V3 | Supply |

J5 uses JST SH at 1.0 mm pitch: BM06B-SRSS-TB(LF)(SN) PCB header, mating SHR-06V-S housing or SHR-06V-S-B handling-tab version, with SSH-003T-P0.2-H contacts. Check the [complete expansion pinouts](https://docs.ditronix.net/projects/ipem-s3-ai/Expansion-Header) for connector views and mating parts.

## Shared-bus use

- MOSI, MISO and clock are shared on the metering bus; each selected peripheral needs the correct chip-select handling.
- Keep unselected devices from driving MISO. Coordinate firmware access and the driver's SPI configuration.
- Use 3V3 logic and appropriate accessory power. Disconnect power before attaching a harness.

## ATM90E36A DMA exception

JP9 normally selects SPI on pins 2-3, Low. DMA on pins 1-2, High, reverses the metering bus roles: the ATM90E36A streams raw waveform samples as SPI master and the host receives as slave. The Ethernet bus remains separate. Coordinate any MicroSD or external-device use and do not drive the metering bus with competing masters. See [ATM90E36A DMA mode](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Mode).

[Expansion Ports and Pinouts](https://docs.ditronix.net/projects/ipem-s3-ai/Expansion-Ports-and-Pinouts) · [I2C](https://docs.ditronix.net/projects/ipem-s3-ai/I2C) · [GPIO pin matrix](https://docs.ditronix.net/projects/ipem-s3-ai/GPIO-Pin-Matrix) · [Board devices and functions](https://docs.ditronix.net/projects/ipem-s3-ai/Board-Devices-and-Functions)

## Related illustrated guides

- [12-Way Expansion Header Pinout](https://docs.ditronix.net/projects/ipem-s3-ai/Expansion-Header)
