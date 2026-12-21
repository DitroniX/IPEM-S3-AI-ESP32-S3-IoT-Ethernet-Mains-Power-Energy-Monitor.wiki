# RS485 Interface and Termination

S3 uses the CS48520AD line transceiver for the A/B/GND terminal block. It supplies the RS485 electrical interface; the selected firmware implements Modbus, DMX or another protocol. The S3 RS485 port is not galvanically isolated.

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-RS485-End-of-Line.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-RS485-End-of-Line.png" alt="RS485 terminal connections and JP1 termination" width="2000" /></a>

## Terminal connections

Connect the differential data pair and signal common according to the connected equipment's documentation. Verify A/B polarity rather than assuming every manufacturer's naming convention is identical. The GPIO matrix lists TX on GPIO17, RX on GPIO18 and direction enable on GPIO45.

## JP1 - 120-ohm termination

Fit JP1 when this board occupies a bus end that requires termination. Leave it open at intermediate nodes. A normal RS485 line is terminated at its two physical ends; do not enable a terminator on every device or add a second terminator in parallel at the same end. Termination and bus biasing are different functions.

## Status LEDs

| LED | Indication |
|---|---|
| RX green | Receive activity |
| TX red | Transmit activity |
| EN yellow | Receive mode / driver disabled |

Activity LEDs do not prove correct bus polarity, protocol settings or successful communication. Configure the baud rate, framing, direction control and protocol in firmware for the attached equipment.

For DMX512, use [DMX Lighting Control](https://docs.ditronix.net/projects/ipem-s3-ai/DMX-Lighting-Control): 250 kbit/s, 8N2 and DMX framing, with far-end termination appropriate to a DMX line.

[Interfaces and measurements](https://docs.ditronix.net/projects/ipem-s3-ai/Interfaces-and-Measurements) · [Jumper configurations](https://docs.ditronix.net/projects/ipem-s3-ai/Jumper-Configurations) · [GPIO pin matrix](https://docs.ditronix.net/projects/ipem-s3-ai/GPIO-Pin-Matrix)

## Related illustrated guides

- [DMX Lighting Control](https://docs.ditronix.net/projects/ipem-s3-ai/DMX-Lighting-Control)
