# Board devices and interfaces diagram

A graphical overview of the IPEM S3-AI devices, communication buses, GPIO connections, and power distribution, based on schematic revision **1.2611.104**. The separate ATM and Ethernet SPI buses and the S3 PoE power path are shown explicitly.

<p><a href="https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Diagrams/IPEM-S3-AI-Board-Devices-and-Interfaces-1.2611.104.pdf" target="_blank" rel="noopener noreferrer"><strong>Open printable PDF — A3 landscape</strong></a> · <a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/IPEM-S3-AI-Board-Devices-and-Interfaces-1.2611.104.svg" target="_blank" rel="noopener noreferrer">Open vector SVG</a></p>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/IPEM-S3-AI-Board-Devices-and-Interfaces-1.2611.104.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/IPEM-S3-AI-Board-Devices-and-Interfaces-1.2611.104.png" alt="IPEM S3-AI devices and interfaces, including the separate SPI buses and isolated PoE power path" /></a>

**Click the diagram to open the full-size image in a new tab.** Use the PDF link above for a printable, single-page diagram with print margins. It is prepared for A3 landscape; it can also be scaled to the selected paper size when printing.

## S3 PoE power path

The S3 PoE path is **RJ45 PoE → Si3402-B and isolated DC–DC converter → 12 V output → AP63203 main regulator → 3.3 V rail**. The LM2775 supplies the auxiliary 5 V rail. USB and the external AC/DC input are separate power-source paths into the main supply.

This PoE circuit belongs to the S3 board. The diagram is a functional overview; component values, protection circuits, and jumper connections remain in the full schematic.

## Related references

- [Board devices and functions](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) — the canonical device inventory, purposes, and firmware references.
- [Schematic diagrams](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Schematic-Diagrams) — the full revision 104 schematic PDFs.
- [PoE details](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/PoE-(Power-over-Ethernet)).
- [GPIO pin matrix](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/GPIO-Pin-Matrix).
- [I2C bus](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/I2C).
