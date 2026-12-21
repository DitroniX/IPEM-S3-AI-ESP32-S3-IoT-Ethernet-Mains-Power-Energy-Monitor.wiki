# DMX Lighting Control

IPEM S3-AI can use its RS485 transceiver for DMX512 lighting control or reception with suitable firmware. The transceiver provides the electrical interface; it does not implement the DMX protocol by itself. Unlike the isolated interface described on the IPEM Plus page, the S3 RS485 port is **not galvanically isolated**.

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-DMX-Lighting-Control.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-DMX-Lighting-Control.png" alt="IPEM S3-AI DMX512 lighting interface and termination" width="2000" /></a>

## What is DMX?

DMX means Digital Multiplex. It carries control values for lighting and effects equipment, from a small installation to a stage-lighting system. Ordinary DMX512 sends data from a controller to receivers; it is not a request-and-response protocol. RDM is a separate extension and requires explicit firmware support.

The [ESPRanger controller demonstration](https://www.youtube.com/shorts/09PyMsuPtvU) illustrates the application; it is not an S3 firmware installation guide.

## DMX512 and channel allocation

A universe contains up to 512 data slots. Each slot carries a value from 0 to 255. A fixture can use several slots, so 512 slots does not mean 512 independently controlled fixtures in every installation. Set each fixture's start address and channel mode to match the controller.

A normal lighting packet starts with a Break and Mark After Break, followed by a start-code slot and the channel data. The usual start code for lighting data is 0x00.

## Connect the S3 interface

- Use the S3's black **A, B and GND** terminal block.
- Connect the differential data pair and signal common to the fixture's documented DMX input.
- Standard DMX signal pin functions are **pin 1: common**, **pin 2: Data −**, **pin 3: Data +**. Check the connector view and fixture documentation before wiring.
- Do not infer Data +/− solely from another manufacturer's A/B naming. Confirm polarity against the S3 transceiver documentation and the fixture pinout.
- The S3 has no built-in XLR connector. Use an appropriately wired lead or interface; consider an isolated DMX interface where the installation requires one.

## XLR connectors and cables

DMX equipment can use three-pin or five-pin XLR connectors. Check the fixture's connector and pinout rather than relying on its appearance. The three S3 terminals carry only the primary data pair and common; they do not provide an additional data pair.

Use cable intended for DMX/RS485 data, nominally 120 Ω characteristic impedance. An audio cable with the same connector is not automatically suitable. Daisy-chain the fixtures and follow the fixture manufacturer's guidance; use a suitable DMX splitter rather than a passive star where branches are needed.

## Termination and JP1

Terminate the far end of the DMX line with 120 Ω across the data pair. Many fixtures provide an end-of-line switch; an external terminator is another option. Do not enable termination on every fixture.

On the S3, **JP1 fits the onboard 120 Ω termination**. Fit it when the S3 is the last receiver at the end of the DMX line. Leave it open at an intermediate position. When the S3 is the transmitting controller, terminate the far-end receiver; do not treat the board jumper as a substitute for far-end termination or add duplicate terminators.

## Baud rate and firmware

**DMX512 runs at 250 kbit/s: 250,000 bit/s, 8 data bits, no parity and 2 stop bits (8N2).** Each bit lasts 4 μs; a data slot contains a start bit, eight data bits and two stop bits.

Suitable S3 firmware must generate or recognise the Break, Mark After Break and start code, as well as the slot data. Configuring a serial port to 250 kbit/s alone does not create a complete DMX controller or receiver. Configure the board's transmit-enable signal correctly for the selected role.

RX green, TX red and EN yellow LEDs help identify activity; the EN indication corresponds to receive mode/driver disabled on this board. LED activity does not prove correct polarity, DMX framing or successful fixture operation.

Protocol reference: [Microchip TB3204 — DMX-512 using the UART](https://ww1.microchip.com/downloads/en/AppNotes/TB3204-DMX-512-using-UART-90003204A.pdf).

## Related S3 documentation

- [Interfaces and measurements](https://docs.ditronix.net/projects/ipem-s3-ai/Interfaces-and-Measurements)
- [Jumper configurations](https://docs.ditronix.net/projects/ipem-s3-ai/Jumper-Configurations)
- [GPIO pin matrix](https://docs.ditronix.net/projects/ipem-s3-ai/GPIO-Pin-Matrix)
- [Board devices and functions](https://docs.ditronix.net/projects/ipem-s3-ai/Board-Devices-and-Functions)
- [Schematic diagrams](https://docs.ditronix.net/projects/ipem-s3-ai/Schematic-Diagrams)
