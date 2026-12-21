IPEM S3-AI has **four board-power options: AC, DC, PoE and USB**.

## Power options

| Option | Connection | Supply |
|---|---|---|
| 1. AC | AC1 / V1 and GND, with JP34 fitted | Isolated low-voltage AC transformer; approximately 8-19V AC RMS |
| 2. DC | Orange DC input terminal and GND | 5-20V DC, observing polarity |
| 3. PoE | RJ45 Ethernet connector | Compatible active PoE switch or injector; onboard conversion provides 12V |
| 4. USB | USB-C connector | 5V VBUS, including during setup and serial logging |

**All four could equally be connected at the same time.** The board's diode-protected supply paths prevent back-feeding between these inputs. Their voltages are not added together. Use supplies with adequate capacity and remain within each input's ratings.

## Protection

The power paths use Schottky diodes for supply isolation/back-feed protection. This does not mean that every signal connector is galvanically isolated. Never connect mains directly to the board's low-voltage AC or DC terminals.

## JP34 - power from AC1

Fit JP34 when AC1 should also power the IPEM S3-AI board. Leave JP34 open when AC1 is used for voltage sensing only and another input powers the board.

For split- or three-phase voltage inputs, leave the **JP32/JP33 voltage-sharing links removed**. AC board power, when enabled, is drawn from AC1 only.

## Split- and three-phase measurement balance

Powering the board from the AC1 sensing transformer adds load and can slightly reduce its sensed voltage. Allow for this potential imbalance against other phase references. Prefer separate DC, USB or PoE power for balanced sensing, and calibrate using the final power and sensor configuration.

See [PoE Power over Ethernet](https://docs.ditronix.net/projects/ipem-s3-ai/PoE-(Power-over-Ethernet)) for the optional JP6 preload and its board location. Further discussion is available in [AC Powering of IPEM Boards](https://github.com/DitroniX/DitroniX/discussions/8).

## Configuration graphics

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-DC-and-AC-Board-Power.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-DC-and-AC-Board-Power.png" alt="IPEM S3-AI DC and AC Board Power" width="2000" /></a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-PoE-Preload-and-Status.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-PoE-Preload-and-Status.png" alt="IPEM S3-AI PoE Preload and Status" width="2000" /></a>
