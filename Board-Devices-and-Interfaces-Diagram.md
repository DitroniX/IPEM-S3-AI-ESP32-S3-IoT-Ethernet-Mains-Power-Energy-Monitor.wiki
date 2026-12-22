# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Schematic-Diagrams) provide the component-level wiring.

## IPEM S3-AI — 1.2611.104

<a href="https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Documents/Diagrams/ipem-s3-ai-Board-Devices-and-Interfaces-1.2611.104-r2.pdf?v=8b401b0e3c1e4e2d" target="_blank" rel="noopener noreferrer">Printable PDF — IPEM S3-AI — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/ipem-s3-ai-Board-Devices-and-Interfaces-1.2611.104-r2.svg?v=4e9ed07573e618e2" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/ipem-s3-ai-Board-Devices-and-Interfaces-1.2611.104-r2.png?v=77f771c5376f31f9" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/ipem-s3-ai-Board-Devices-and-Interfaces-1.2611.104-r2.png?v=77f771c5376f31f9" alt="IPEM S3-AI board devices and interfaces diagram, including the isolated PoE power path" /></a>

**Open the image in a new tab, then click it to zoom to 100%.** The browser initially fits the image to the window. The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- Separate ATM and Ethernet SPI buses.
- S3 only: RJ45 → Si3402-B isolated PoE → 12 V.
- AP63203 → 3.3 V; LM2775 → auxiliary 5 V.


## Related references

- [Board devices and functions](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Schematic-Diagrams)
- [GPIO Pin Matrix](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/GPIO-Pin-Matrix)
- [I2C](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/I2C)


## Related illustrated guides

- [Main Device Topology](https://docs.ditronix.net/projects/ipem-s3-ai/Board-Devices-and-Functions)
