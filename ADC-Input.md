# ADC Input

The green ADC IN/GND terminal accepts an external DC measurement signal. It is separate from the orange board-power input. JP4 selects which input path reaches the ADS1115.

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-ADC-Input-Selection.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-ADC-Input-Selection.png" alt="ADC range and JP4 orientation" width="2000" /></a>

| Selection | JP4 jumper | External range | ADS1115 input |
|---|---|---|---|
| A - low voltage | Pins 2-3 | 0-3.3V DC | ADC2 |
| B - high voltage | Pins 1-2 | About 5-75V DC through the board divider | ADC3 |

Fit one jumper to the selected pair. Match the vertical pin orientation in the graphic. Disconnect the signal source and board power before changing JP4, select the range first, then connect ADC IN and GND. Never connect mains directly; this input is not galvanically isolated.

Configure the corresponding ADS1115 channel, scaling and gain in firmware. ADC gain settings do not increase the permitted pin voltage. Check the connected source, board revision and range before applying voltage.

[Interfaces and measurements](https://docs.ditronix.net/projects/ipem-s3-ai/Interfaces-and-Measurements) · [Jumper configurations](https://docs.ditronix.net/projects/ipem-s3-ai/Jumper-Configurations) · [Board devices and functions](https://docs.ditronix.net/projects/ipem-s3-ai/Board-Devices-and-Functions)
