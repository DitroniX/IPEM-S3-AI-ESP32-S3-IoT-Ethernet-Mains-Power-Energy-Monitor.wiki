# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Schematic-Diagrams) provide the component-level wiring.

## IPEM S3-AI — 1.2611.104

<a href="https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Diagrams/ipem-s3-ai-Board-Devices-and-Interfaces-1.2611.104-r2.pdf" target="_blank" rel="noopener noreferrer">Printable PDF — IPEM S3-AI — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-s3-ai-Board-Devices-and-Interfaces-1.2611.104-r2.svg" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-s3-ai-Board-Devices-and-Interfaces-1.2611.104-r2.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-s3-ai-Board-Devices-and-Interfaces-1.2611.104-r2.png" alt="IPEM S3-AI board devices and interfaces diagram, including the isolated PoE power path" /></a>

**Click the image to open it full size in a new tab.** The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- Separate ATM and Ethernet SPI buses.
- S3 only: RJ45 → Si3402-B isolated PoE → 12 V.
- AP63203 → 3.3 V; LM2775 → auxiliary 5 V.

Schematic source: **IPEM S3-AI ESP32-S3 ATM90E36A 1.2611.104.sch**, 3 sheets. The source fingerprint is recorded in the coverage file. Assembly options and user-added peripherals are not automatically fitted.

<details>
<summary>Schematic-to-diagram coverage — 400 physical parts</summary>

Every packaged part in the reviewed schematic is accounted for below. Named devices appear on the diagram; resistors, capacitors, protection devices, connectors, and test points may be grouped in a functional block or supporting-circuit detail. Drawing frames and supply symbols are not physical devices.

[Download coverage CSV](https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-s3-ai-Board-Devices-and-Interfaces-1.2611.104-r2-coverage.csv) · [Coverage JSON and source fingerprint](https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-s3-ai-Board-Devices-and-Interfaces-1.2611.104-r2-coverage.json)

| Reference | Device / value | Schematic sheet | Diagram block or associated detail |
| --- | --- | --- | --- |
| J3 | JST12P | 1 | I²C devices |
| 3V1 | TP | 3 | Supporting circuitry and interconnect |
| 12V | TP | 3 | Supporting circuitry and interconnect |
| U14 | AP63203WU-7 | 3 | Supply and power distribution |
| C115 | 100n 100V | 3 | Supporting circuitry and interconnect |
| L2 | 6u8 2.4A | 3 | Supporting circuitry and interconnect |
| C104 | 100n 100V | 3 | Supporting circuitry and interconnect |
| D27 | RB168VAM150 | 3 | Supporting circuitry and interconnect |
| C111 | 220u 35V | 3 | Supporting circuitry and interconnect |
| C119 | 100n 100V | 3 | Supporting circuitry and interconnect |
| CF1 | TP | 3 | SPI, radio, and storage |
| CF2 | TP | 3 | SPI, radio, and storage |
| ZX1 | TP | 3 | SPI, radio, and storage |
| WO | TP | 3 | SPI, radio, and storage |
| C82 | 47u 6V3 | 3 | Supporting circuitry and interconnect |
| C83 | 100n 10V | 3 | Supporting circuitry and interconnect |
| U13 | ATM90E36A-AU | 3 | SPI, radio, and storage |
| X2 | 16.384MHz | 3 | SPI, radio, and storage |
| C73 | 100n 10V | 3 | Supporting circuitry and interconnect |
| C72 | 47u 6V3 | 3 | Supporting circuitry and interconnect |
| C74 | 47u 6V3 | 3 | Supporting circuitry and interconnect |
| C75 | 100n 10V | 3 | Supporting circuitry and interconnect |
| C81 | 100n 10V | 3 | SPI, radio, and storage |
| C94 | 18n | 3 | SPI, radio, and storage |
| C95 | 18n | 3 | SPI, radio, and storage |
| C96 | 18n | 3 | SPI, radio, and storage |
| C97 | 18n | 3 | SPI, radio, and storage |
| C98 | 18n | 3 | SPI, radio, and storage |
| C99 | 18n | 3 | SPI, radio, and storage |
| STAR_POINT | DNP | 3 | Supporting circuitry and interconnect |
| D14 | Red | 3 | Supporting circuitry and interconnect |
| D15 | Green | 3 | Supporting circuitry and interconnect |
| D16 | Blue | 3 | Supporting circuitry and interconnect |
| D17 | Yellow | 3 | Supporting circuitry and interconnect |
| CF3 | TP | 3 | SPI, radio, and storage |
| CF4 | TP | 3 | SPI, radio, and storage |
| ZX2 | TP | 3 | SPI, radio, and storage |
| ZX3 | TP | 3 | SPI, radio, and storage |
| IRQ1 | TP | 3 | SPI, radio, and storage |
| IRQ2 | TP | 3 | SPI, radio, and storage |
| VP1 | TP | 3 | SPI, radio, and storage |
| VP2 | TP | 3 | SPI, radio, and storage |
| VP3 | TP | 3 | SPI, radio, and storage |
| RST | TP | 3 | SPI, radio, and storage |
| R109 | 1K0 | 3 | SPI, radio, and storage |
| R110 | 1K0 | 3 | SPI, radio, and storage |
| R111 | 1K0 | 3 | SPI, radio, and storage |
| R12 | 5K1 | 1 | SPI, radio, and storage |
| R4 | 5K1 | 1 | Serial interfaces and programming |
| R9 | 5K1 | 1 | I²C devices |
| R11 | 5K1 | 1 | I²C devices |
| R22 | 5K1 | 1 | SPI, radio, and storage |
| R1 | 5K1 | 1 | SPI, radio, and storage |
| R3 | 5K1 | 1 | SPI, radio, and storage |
| R5 | 5K1 | 1 | SPI, radio, and storage |
| R118 | 5K1 | 3 | SPI, radio, and storage |
| R119 | 5K1 | 3 | SPI, radio, and storage |
| R120 | 5K1 | 3 | SPI, radio, and storage |
| R121 | 5K1 | 3 | SPI, radio, and storage |
| D22 | Green | 3 | Supporting circuitry and interconnect |
| R126 | 24K3 | 3 | Supporting circuitry and interconnect |
| +VBUS | TP | 3 | Supporting circuitry and interconnect |
| C7 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C6 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| S1 | SW | 3 | Serial interfaces and programming |
| C88 | 100n 10V | 3 | Serial interfaces and programming |
| S2 | SW | 3 | Serial interfaces and programming |
| C89 | 100n 10V | 3 | Serial interfaces and programming |
| U8 | TMP102 | 1 | I²C devices |
| C26 | 100n 10V | 1 | Supporting circuitry and interconnect |
| U12 | P24C64C | 3 | I²C devices |
| C77 | 100n 10V | 3 | Supporting circuitry and interconnect |
| R54 | 5K1 | 1 | I²C devices |
| JP20 | 2P | 3 | SPI, radio, and storage |
| JP21 | 2P | 3 | SPI, radio, and storage |
| JP24 | 2P | 3 | SPI, radio, and storage |
| JP25 | 2P | 3 | SPI, radio, and storage |
| JP14 | 3P | 3 | SPI, radio, and storage |
| JP17 | 3P | 3 | SPI, radio, and storage |
| R98 | 5K1 | 3 | Supporting circuitry and interconnect |
| R101 | 5K1 | 3 | Supporting circuitry and interconnect |
| JP28 | 2P | 3 | SPI, radio, and storage |
| JP29 | 2P | 3 | SPI, radio, and storage |
| R18 | DNP | 1 | Controller and host |
| JP9 | 3P | 3 | SPI, radio, and storage |
| R91 | 5K1 | 3 | Supporting circuitry and interconnect |
| D5 | RB168VAM150 | 1 | Supporting circuitry and interconnect |
| J4 | TYPE C | 1 | Serial interfaces and programming |
| R52 | 5K1 | 1 | Supporting circuitry and interconnect |
| R53 | 5K1 | 1 | Supporting circuitry and interconnect |
| U6 | UMH3N | 1 | Serial interfaces and programming |
| U7 | CH343P | 1 | Serial interfaces and programming |
| C20 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C19 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C15 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| C18 | 100n 10V | 1 | Supporting circuitry and interconnect |
| U1 | CS48520AD | 1 | Serial interfaces and programming |
| R13 | 24K3 | 1 | Supporting circuitry and interconnect |
| R21 | 5K1 | 1 | Supporting circuitry and interconnect |
| R8 | 5K1 | 1 | Supporting circuitry and interconnect |
| R15 | 120R | 1 | Supporting circuitry and interconnect |
| R7 | 5K1 | 1 | Serial interfaces and programming |
| R17 | 5K1 | 1 | Serial interfaces and programming |
| JP1 | 2P | 1 | Supporting circuitry and interconnect |
| D4 | Red | 1 | Serial interfaces and programming |
| D25 | Green | 3 | Supporting circuitry and interconnect |
| R128 | 24K3 | 3 | Supporting circuitry and interconnect |
| D29 | WS2812B | 3 | GPIO, analogue, and local control |
| C106 | 4u7 6V3 | 3 | Supporting circuitry and interconnect |
| D3 | Yellow | 1 | Serial interfaces and programming |
| C8 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C22 | 100n 10V | 1 | Serial interfaces and programming |
| +5V_ISO | TP | 3 | Supporting circuitry and interconnect |
| R19 | 5K1 | 1 | Controller and host |
| R2 | 5K1 | 1 | Serial interfaces and programming |
| ALM | TP | 3 | I²C devices |
| D1 | Green | 1 | Serial interfaces and programming |
| U5 | PC817C | 1 | GPIO, analogue, and local control |
| D21 | Red | 3 | Supporting circuitry and interconnect |
| R125 | 24K3 | 3 | Controller and host |
| JP4 | 3P | 1 | Supporting circuitry and interconnect |
| R88 | 2R4 | 3 | Supporting circuitry and interconnect |
| R92 | 2R4 | 3 | Supporting circuitry and interconnect |
| C78 | 18n | 3 | SPI, radio, and storage |
| R93 | 1K0 | 3 | SPI, radio, and storage |
| R89 | 1K0 | 3 | SPI, radio, and storage |
| R94 | 1K0 | 3 | Supporting circuitry and interconnect |
| R90 | 1K0 | 3 | Supporting circuitry and interconnect |
| C80 | 18n | 3 | Supporting circuitry and interconnect |
| C76 | 18n | 3 | Supporting circuitry and interconnect |
| JP8 | 3P | 3 | Supporting circuitry and interconnect |
| JP11 | 3P | 3 | Supporting circuitry and interconnect |
| JP7 | 3P | 3 | Supporting circuitry and interconnect |
| JP10 | 3P | 3 | Supporting circuitry and interconnect |
| C79 | 18n | 3 | SPI, radio, and storage |
| R95 | 2R4 | 3 | Supporting circuitry and interconnect |
| R99 | 2R4 | 3 | Supporting circuitry and interconnect |
| C85 | 18n | 3 | SPI, radio, and storage |
| R100 | 1K0 | 3 | SPI, radio, and storage |
| R96 | 1K0 | 3 | SPI, radio, and storage |
| R102 | 1K0 | 3 | Supporting circuitry and interconnect |
| R97 | 1K0 | 3 | Supporting circuitry and interconnect |
| C87 | 18n | 3 | Supporting circuitry and interconnect |
| C84 | 18n | 3 | Supporting circuitry and interconnect |
| JP13 | 3P | 3 | Supporting circuitry and interconnect |
| JP16 | 3P | 3 | Supporting circuitry and interconnect |
| JP12 | 3P | 3 | Supporting circuitry and interconnect |
| JP15 | 3P | 3 | Supporting circuitry and interconnect |
| C86 | 18n | 3 | SPI, radio, and storage |
| R103 | 2R4 | 3 | Supporting circuitry and interconnect |
| R106 | 2R4 | 3 | Supporting circuitry and interconnect |
| C91 | 18n | 3 | SPI, radio, and storage |
| R107 | 1K0 | 3 | SPI, radio, and storage |
| R104 | 1K0 | 3 | SPI, radio, and storage |
| R108 | 1K0 | 3 | Supporting circuitry and interconnect |
| R105 | 1K0 | 3 | Supporting circuitry and interconnect |
| C93 | 18n | 3 | Supporting circuitry and interconnect |
| C90 | 18n | 3 | Supporting circuitry and interconnect |
| JP19 | 3P | 3 | Supporting circuitry and interconnect |
| JP23 | 3P | 3 | Supporting circuitry and interconnect |
| JP18 | 3P | 3 | Supporting circuitry and interconnect |
| JP22 | 3P | 3 | Supporting circuitry and interconnect |
| C92 | 18n | 3 | SPI, radio, and storage |
| R112 | 2R4 | 3 | Supporting circuitry and interconnect |
| R131 | 2R4 | 3 | Supporting circuitry and interconnect |
| C101 | 18n | 3 | SPI, radio, and storage |
| R132 | 1K0 | 3 | SPI, radio, and storage |
| R116 | 1K0 | 3 | SPI, radio, and storage |
| R133 | 1K0 | 3 | Supporting circuitry and interconnect |
| R117 | 1K0 | 3 | Supporting circuitry and interconnect |
| C103 | 18n | 3 | Supporting circuitry and interconnect |
| C100 | 18n | 3 | Supporting circuitry and interconnect |
| JP27 | 3P | 3 | Supporting circuitry and interconnect |
| JP31 | 3P | 3 | Supporting circuitry and interconnect |
| JP26 | 3P | 3 | Supporting circuitry and interconnect |
| JP30 | 3P | 3 | Supporting circuitry and interconnect |
| C102 | 18n | 3 | SPI, radio, and storage |
| R134 | 100K | 3 | SPI, radio, and storage |
| R137 | 100K | 3 | SPI, radio, and storage |
| R139 | 100K | 3 | SPI, radio, and storage |
| R135 | 1K0 | 3 | SPI, radio, and storage |
| R138 | 1K0 | 3 | SPI, radio, and storage |
| R140 | 1K0 | 3 | SPI, radio, and storage |
| JP32 | 2P | 3 | Supporting circuitry and interconnect |
| JP33 | 2P | 3 | Supporting circuitry and interconnect |
| JP34 | 2P | 3 | Supporting circuitry and interconnect |
| C16 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C17 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R49 | 5K1 | 1 | I²C devices |
| R50 | 5K1 | 1 | Supporting circuitry and interconnect |
| C13 | 100n 10V | 1 | I²C devices |
| R36 | 24K3 | 1 | I²C devices |
| VDC | TP | 1 | I²C devices |
| C10 | 100n 10V | 1 | I²C devices |
| C11 | 100n 10V | 1 | Supporting circuitry and interconnect |
| U4 | ADS1115 | 1 | I²C devices |
| C12 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| ADC2 | TP | 1 | I²C devices |
| ADC1 | TP | 1 | I²C devices |
| ADC3 | TP | 1 | I²C devices |
| R39 | 5K1 | 1 | Supporting circuitry and interconnect |
| J5 | JST6P-V | 1 | SPI, radio, and storage |
| R10 | 5K1 | 1 | SPI, radio, and storage |
| C23 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| D24 | Green | 3 | Supporting circuitry and interconnect |
| R129 | 24K3 | 3 | Supporting circuitry and interconnect |
| TB10 | TB2-OR | 1 | Supporting circuitry and interconnect |
| TB4 | TB2-GY | 1 | Supporting circuitry and interconnect |
| TB3 | TB2-GY | 1 | Supporting circuitry and interconnect |
| TB1 | TB3-BK | 1 | Supporting circuitry and interconnect |
| TB7 | TB2-GN | 1 | Supporting circuitry and interconnect |
| TB5 | TB2-GY | 1 | Supporting circuitry and interconnect |
| TB6 | TB2-GY | 1 | Supporting circuitry and interconnect |
| TB8 | TB2-GY | 1 | Supporting circuitry and interconnect |
| TB9 | TB2-GY | 1 | Supporting circuitry and interconnect |
| TB2 | TB2-GN | 1 | Supporting circuitry and interconnect |
| U15 | LM2775DSGR | 3 | Supply and power distribution |
| C108 | 100n 10V | 3 | Supporting circuitry and interconnect |
| C105 | 4u7 6V3 | 3 | Supporting circuitry and interconnect |
| C107 | 4u7 6V3 | 3 | Supporting circuitry and interconnect |
| C109 | 47u 6V3 | 3 | Supporting circuitry and interconnect |
| C110 | 100n 10V | 3 | Supporting circuitry and interconnect |
| D20 | Red | 3 | Controller and host |
| R124 | 24K3 | 3 | Supporting circuitry and interconnect |
| ADC_ALRT | TP | 3 | I²C devices |
| C118 | 1000u 6V3 | 3 | Supporting circuitry and interconnect |
| GPIO1 | TP | 3 | Controller and host |
| D23 | Green | 3 | Supporting circuitry and interconnect |
| R127 | 24K3 | 3 | Supporting circuitry and interconnect |
| C5 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| C114 | 10u 35V | 3 | Supporting circuitry and interconnect |
| R41 | 1K0 | 1 | Controller and host |
| R38 | 5K1 | 1 | I²C devices |
| R40 | 5K1 | 1 | Supporting circuitry and interconnect |
| D28 | RB168VAM150 | 3 | Supporting circuitry and interconnect |
| C113 | 100n 100V | 3 | Supporting circuitry and interconnect |
| J2 | SMA F MHF1/50 | 1 | Supporting circuitry and interconnect |
| R51 | 5K1 | 1 | I²C devices |
| R16 | 22R | 1 | Serial interfaces and programming |
| R6 | 22R | 1 | Serial interfaces and programming |
| D2 | SM712 | 1 | Supporting circuitry and interconnect |
| RV1 | VR25V | 1 | Supporting circuitry and interconnect |
| D6 | PESD5V0X1BCAL | 1 | Serial interfaces and programming |
| D7 | PESD5V0X1BCAL | 1 | Serial interfaces and programming |
| C4 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| C25 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| D18 | Yellow | 3 | Supporting circuitry and interconnect |
| R122 | 100K | 3 | Supporting circuitry and interconnect |
| C1 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| U9 | W5500 | 2 | SPI, radio, and storage |
| X1 | 25MHz | 2 | SPI, radio, and storage |
| R60 | 22R | 2 | Supporting circuitry and interconnect |
| R64 | 22R | 2 | Supporting circuitry and interconnect |
| R68 | 22R | 2 | Supporting circuitry and interconnect |
| R67 | 22R | 2 | Supporting circuitry and interconnect |
| R70 | 1K0 | 2 | Supporting circuitry and interconnect |
| R73 | 1K0 | 2 | Supporting circuitry and interconnect |
| C35 | 18pF | 2 | SPI, radio, and storage |
| C36 | 18pF | 2 | SPI, radio, and storage |
| R123 | 5K1 | 3 | Supporting circuitry and interconnect |
| R28 | 5K1 | 1 | SPI, radio, and storage |
| C33 | 100n 10V | 2 | Supporting circuitry and interconnect |
| R71 | 12K4 0.5% | 2 | Supporting circuitry and interconnect |
| R69 | DNP | 2 | SPI, radio, and storage |
| R59 | 49R9 | 2 | Supporting circuitry and interconnect |
| R65 | 49R9 | 2 | Supporting circuitry and interconnect |
| C28 | 6n8 6V3 | 2 | Supporting circuitry and interconnect |
| C29 | 6n8 6V3 | 2 | Supporting circuitry and interconnect |
| R55 | 49R9 | 2 | Supporting circuitry and interconnect |
| R57 | 49R9 | 2 | Supporting circuitry and interconnect |
| C27 | 18n | 2 | Supporting circuitry and interconnect |
| C38 | 10n | 2 | Supporting circuitry and interconnect |
| C37 | 4u7 6V3 | 2 | Supporting circuitry and interconnect |
| R72 | 10R | 2 | Supporting circuitry and interconnect |
| D19 | Green | 3 | SPI, radio, and storage |
| R63 | 5K1 | 2 | Supporting circuitry and interconnect |
| R62 | 5K1 | 2 | Supporting circuitry and interconnect |
| R61 | 5K1 | 2 | Supporting circuitry and interconnect |
| FB6 | FB 330R 150mR | 2 | Supporting circuitry and interconnect |
| C42 | 100n 10V | 2 | Supporting circuitry and interconnect |
| C43 | 100n 10V | 2 | Supporting circuitry and interconnect |
| C39 | 100n 10V | 2 | Supporting circuitry and interconnect |
| C40 | 100n 10V | 2 | Supporting circuitry and interconnect |
| C41 | 100n 10V | 2 | Supporting circuitry and interconnect |
| C44 | 100n 10V | 2 | Supporting circuitry and interconnect |
| C45 | 100n 10V | 2 | Supporting circuitry and interconnect |
| C46 | 100n 10V | 2 | Supporting circuitry and interconnect |
| C47 | 100n 10V | 2 | Supporting circuitry and interconnect |
| C32 | 47u 6V3 | 2 | Supporting circuitry and interconnect |
| C49 | 4u7 6V3 | 2 | Supporting circuitry and interconnect |
| C48 | 100n 10V | 2 | Supporting circuitry and interconnect |
| C50 | 47u 6V3 | 2 | Supporting circuitry and interconnect |
| U2 | ESP32-S3-WROOM-1U-N16R8 | 1 | Controller and host |
| J6 | HR873168AE | 2 | SPI, radio, and storage |
| U3 | DS3231SN | 1 | I²C devices |
| J1 | Batt | 1 | Supporting circuitry and interconnect |
| C9 | 100n 10V | 1 | Supporting circuitry and interconnect |
| U10 | SI3402-B | 2 | Supply and power distribution |
| FB2 | FB 330R 150mR | 2 | Supply and power distribution |
| FB3 | FB 330R 150mR | 2 | Supply and power distribution |
| FB4 | FB 330R 150mR | 2 | Supply and power distribution |
| FB5 | FB 330R 150mR | 2 | Supply and power distribution |
| D11 | DFLT30A-7 | 2 | Supporting circuitry and interconnect |
| D9 | 1N4148WS | 2 | Supporting circuitry and interconnect |
| T1 | FA2732-AL | 2 | Supporting circuitry and interconnect |
| D12 | MB16F | 2 | Supply and power distribution |
| D13 | MB16F | 2 | Supply and power distribution |
| U11 | VO618A-3X017T | 2 | Supply and power distribution |
| ZR1 | TLV431ASNT1G | 2 | Supply and power distribution |
| R76 | 5K1 | 2 | Supporting circuitry and interconnect |
| D10 | RB168VAM150 | 2 | Supporting circuitry and interconnect |
| R86 | 5K1 | 2 | Supporting circuitry and interconnect |
| R87 | 5K1 | 2 | Supporting circuitry and interconnect |
| R81 | 88K7 | 2 | Supporting circuitry and interconnect |
| R77 | 1K0 | 2 | Supporting circuitry and interconnect |
| R78 | 1K0 | 2 | Supporting circuitry and interconnect |
| R79 | 1K0 | 2 | Supporting circuitry and interconnect |
| C69 | 10n | 2 | Supporting circuitry and interconnect |
| C67 | 18n | 2 | Supporting circuitry and interconnect |
| C70 | 100n 10V | 2 | Supporting circuitry and interconnect |
| R75 | 24K3 | 2 | Supporting circuitry and interconnect |
| R83 | 49R9 | 2 | Supply and power distribution |
| C61 | 100n 100V | 2 | Supply and power distribution |
| C53 | 100n 100V | 2 | Supporting circuitry and interconnect |
| D8 | PDS5100H | 2 | Supporting circuitry and interconnect |
| R74 | 22R | 2 | Supporting circuitry and interconnect |
| C59 | 18pF | 2 | Supporting circuitry and interconnect |
| C58 | 18pF | 2 | Supporting circuitry and interconnect |
| L1 | 1u 1.7A | 2 | Supporting circuitry and interconnect |
| TP1 | 12V_POE | 3 | Supporting circuitry and interconnect |
| C3 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| C2 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| C24 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R24 | 5K1 | 1 | SPI, radio, and storage |
| R26 | 5K1 | 1 | SPI, radio, and storage |
| R27 | 5K1 | 1 | SPI, radio, and storage |
| JP2 | 3P | 1 | GPIO, analogue, and local control |
| JP3 | 3P | 1 | GPIO, analogue, and local control |
| R47 | 10R | 1 | Supporting circuitry and interconnect |
| D26 | Green | 3 | Supply and power distribution |
| R130 | 100K | 3 | Supporting circuitry and interconnect |
| R115 | 100K | 3 | Supporting circuitry and interconnect |
| F1 | 1A/72V/SB | 2 | Supporting circuitry and interconnect |
| R30 | 5K1 | 1 | SPI, radio, and storage |
| R31 | 5K1 | 1 | Controller and host |
| R14 | 5K1 | 1 | I²C devices |
| R23 | 5K1 | 1 | Controller and host |
| R25 | 5K1 | 1 | SPI, radio, and storage |
| R37 | 5K1 | 1 | Controller and host |
| SD1 | MicroSD | 2 | SPI, radio, and storage |
| R58 | 5K1 | 2 | Supporting circuitry and interconnect |
| R56 | 5K1 | 2 | Supporting circuitry and interconnect |
| C31 | 100n 10V | 2 | Supporting circuitry and interconnect |
| C30 | 47u 6V3 | 2 | Supporting circuitry and interconnect |
| R35 | 5K1 | 1 | Controller and host |
| JP5 | PINHD-1X4RSMD(2X1.5) | 1 | Controller and host |
| R85 | 560R | 2 | Supporting circuitry and interconnect |
| JP6 | 2P | 2 | Supporting circuitry and interconnect |
| C34 | 100n 10V | 2 | Supporting circuitry and interconnect |
| R66 | 10R | 2 | Supporting circuitry and interconnect |
| C55 | 1u 100V | 2 | Supporting circuitry and interconnect |
| C56 | 1u 100V | 2 | Supporting circuitry and interconnect |
| C54 | 10u 100V | 2 | Supporting circuitry and interconnect |
| C62 | 10u 35V | 2 | Supporting circuitry and interconnect |
| C63 | 10u 35V | 2 | Supporting circuitry and interconnect |
| C64 | 10u 35V | 2 | Supporting circuitry and interconnect |
| R34 | 5K1 | 1 | SPI, radio, and storage |
| R33 | 5K1 | 1 | SPI, radio, and storage |
| GND | TP | 2 | Supporting circuitry and interconnect |
| GND_ISO | TP | 2 | Supporting circuitry and interconnect |
| R84 | DNP | 2 | Supporting circuitry and interconnect |
| R82 | 1K0 | 2 | Supply and power distribution |
| R80 | 1K0 | 2 | Supporting circuitry and interconnect |
| C71 | 1n 250V X1/Y2 | 2 | Supply and power distribution |
| R20 | 5K1 | 1 | Serial interfaces and programming |
| R29 | 5K1 | 1 | SPI, radio, and storage |
| C60 | 18pF | 2 | Supporting circuitry and interconnect |
| R136 | 10R | 3 | GPIO, analogue, and local control |
| C21 | 4u7 6V3 | 1 | Supporting circuitry and interconnect |
| C66 | 10u 35V | 2 | Supporting circuitry and interconnect |
| C65 | 10u 35V | 2 | Supporting circuitry and interconnect |
| H | DNP | 3 | Supporting circuitry and interconnect |
| R42 | 1K0 | 1 | Controller and host |
| R43 | 1K0 | 1 | Controller and host |
| R114 | 100K | 3 | Supporting circuitry and interconnect |
| C14 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C57 | 10u 100V | 2 | Supporting circuitry and interconnect |
| FB1 | FB 330R 150mR | 1 | Supporting circuitry and interconnect |
| C112 | 10u 35V | 3 | Supporting circuitry and interconnect |
| C116 | 47u 6V3 | 3 | Supporting circuitry and interconnect |
| C117 | DNP | 3 | Supporting circuitry and interconnect |
| R48 | 100K | 1 | Supporting circuitry and interconnect |
| R44 | 100K | 1 | Supporting circuitry and interconnect |
| R45 | 24K3 | 1 | Supporting circuitry and interconnect |
| R46 | 24K3 | 1 | I²C devices |
| R113 | 100K | 3 | Supporting circuitry and interconnect |
| R32 | 100K | 1 | Supporting circuitry and interconnect |
| C52 | 1n 250V X1/Y2 | 2 | Supporting circuitry and interconnect |
| C51 | 1n 250V X1/Y2 | 2 | Supporting circuitry and interconnect |
| JP35 | 2P | 1 | Supporting circuitry and interconnect |

</details>

## Related references

- [Board devices and functions](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Schematic-Diagrams)
- [GPIO Pin Matrix](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/GPIO-Pin-Matrix)
- [I2C](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/I2C)
