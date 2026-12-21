# OPTO and PWM Output

JP2, JP3 and JP35 configure the shared OUT1/OUT2 connector. Choose the intended mode before connecting a sensor or load. GPIO39 requires compatible firmware; a jumper does not generate PWM by itself.

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-OPTO-and-PWM-Options.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-OPTO-and-PWM-Options.png" alt="OPTO and PWM jumper options" width="2000" /></a>

| Jumper | Selection | Function |
|---|---|---|
| JP2 | Pins 1-2 | OUT1 connected to GPIO39 for data, GPIO or direct PWM |
| JP2 | Pins 2-3 | OUT1 connected to optocoupler collector |
| JP3 | Pins 1-2 | OUT2 provides 3V3 sensor power |
| JP3 | Pins 2-3 | OUT2 connected to optocoupler emitter |
| JP35 | Fitted | Completes the optocoupler's input return to board GND |
| JP35 | Removed | OneWire configuration; connect probe GND separately to board GND |

For OPTO operation, fit JP2 and JP3 at 2-3 and fit JP35. Provide the appropriate external load supply; the collector/emitter pair does not supply 3V3 power. Follow the optocoupler's ratings: 35V and 50mA are absolute maxima, not recommended operating targets. Check load current and PWM response for the actual application.

For OneWire or suitable GPIO-connected sensors, use JP2/JP3 at 1-2 and remove JP35 as shown in the [OneWire guide](https://docs.ditronix.net/projects/ipem-s3-ai/OneWire). Those direct GPIO connections use 3V3 logic and do not provide galvanic isolation.

Disconnect every power source before moving jumpers. Do not mix the connector modes without checking the schematic and accessory requirements.

[Jumper configurations](https://docs.ditronix.net/projects/ipem-s3-ai/Jumper-Configurations) · [Interfaces and measurements](https://docs.ditronix.net/projects/ipem-s3-ai/Interfaces-and-Measurements) · [GPIO pin matrix](https://docs.ditronix.net/projects/ipem-s3-ai/GPIO-Pin-Matrix)
