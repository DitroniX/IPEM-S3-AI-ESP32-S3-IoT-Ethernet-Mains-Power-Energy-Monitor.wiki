# ABC of Set Up and Configuration

IPEM S3-AI uses one ATM90E36A metering IC and an ESP32-S3 controller. It has three low-voltage AC reference inputs and four current inputs: CT1, CT2, CT3 and CT N. Select the installation type, then match its wiring, jumpers and firmware configuration.

## A - Identify the connections and power inputs

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-Terminal-Block-Overview.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-Terminal-Block-Overview.png" alt="Terminal block connections" width="2000" /></a>

- AC1, AC2 and AC3 accept isolated low-voltage AC reference signals, with GND as their common reference. Never connect mains directly to these terminals.
- CT1, CT2, CT3 and CT N are paired sensor inputs. Follow the marked + and - terminals and the sensor's direction convention.
- The ADC input measures a DC signal; it is separate from the board power input.
- The OPTO/OneWire terminals change function with JP2, JP3 and JP35. Set the mode before connecting an accessory.

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-Board-Ports-and-Expansion.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-Board-Ports-and-Expansion.png" alt="Board ports and expansion headers" width="2000" /></a>

USB-C supports power, firmware upload and serial logging. RJ45 provides Ethernet and compatible PoE power. The 12-pin expansion connector carries power, I2C, GPIO, USB data and control signals; the 6-pin connector shares the metering SPI bus. Check the S3 pinout before attaching an accessory.

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-DC-and-AC-Board-Power.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-DC-and-AC-Board-Power.png" alt="Board power options" width="2000" /></a>

Board power can come from external DC, isolated low-voltage AC, USB or PoE. These inputs may coexist through the diode-protected supply paths; their voltages are not added together. Fit JP34 when AC1 should also feed board power; leave it open when AC1 is used only for sensing. Select supplies with adequate capacity for the board and connected accessories.

## B - Select the measurement configuration and jumpers

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-Jumper-Groups-Overview.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-Jumper-Groups-Overview.png" alt="Jumper groups overview" width="2000" /></a>

Disconnect all power sources before changing jumpers. Use the detailed [Jumper Configurations](https://docs.ditronix.net/projects/ipem-s3-ai/Jumper-Configurations) guide for each physical position.

| Installation | AC references | Current inputs | Voltage-sharing links |
|---|---|---|---|
| Single phase | AC1, shared where required | Required channels for the same phase | JP32/JP33 fitted for the illustrated shared-reference baseline |
| Split phase | AC1 and AC3 | CT1 and CT3 | JP32/JP33 removed; fit all six designated split-phase links |
| Three phase | Independent AC1, AC2 and AC3 | CT1, CT2 and CT3 | JP32/JP33 removed |
| Three phase with neutral-current measurement | Independent AC1, AC2 and AC3 | CT1, CT2, CT3 and CT N | JP32/JP33 removed |

The detailed single-, split- and three-phase graphics are linked from the jumper guide rather than repeated here. Neutral-current measurement is the fourth current input; it is not a fourth voltage reference.

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-AC-Voltage-Inputs.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-AC-Voltage-Inputs.png" alt="AC voltage reference choices" width="2000" /></a>

For current-output CTs, set all four selectors in each used channel to pins 1-2. For the illustrated raw Rogowski option, set all four to pins 2-3 and configure the metering integrator appropriately. Four jumpers configure one channel, not the entire board. Check the actual sensor output type before applying this selection.

The S3 has one PM0/PM1 pair. For normal measurements, PM0 (JP14) and PM1 (JP17) both select High, pins 1-2. JP9 is a separate interface-mode selector: normal SPI uses pins 2-3, Low. DMA requires capture firmware and its own setup; it is not a normal-metering default.

## C - Load, configure and verify the firmware

1. Choose the Arduino or PlatformIO project intended for IPEM S3-AI and follow its own README and dependency instructions.
2. Start with the matching board pin assignments and the intended single-, split- or three-phase configuration.
3. Confirm communication with the ATM90E36A before relying on measurements. Invalid or all-ones reads can have several causes, including power, reset, SPI chip select and jumper configuration.
4. Match each current input to its correct AC reference, sensor ratio and direction. Check voltage, current and power direction against a known reference, then calibrate for the actual sensors and voltage transformers.
5. Enable optional RTC, OneWire, ADC, RS485 or DMA functions only with their corresponding wiring and jumper settings.

## Reference documents

- [Board devices and functions](https://docs.ditronix.net/projects/ipem-s3-ai/Board-Devices-and-Functions)
- [Schematic diagrams](https://docs.ditronix.net/projects/ipem-s3-ai/Schematic-Diagrams)
- [Jumper configurations](https://docs.ditronix.net/projects/ipem-s3-ai/Jumper-Configurations)
- [GPIO pin matrix](https://docs.ditronix.net/projects/ipem-s3-ai/GPIO-Pin-Matrix)
- [Firmware example values](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-firmware-example-values)
- [Code documentation](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/)


## Related illustrated guides

- [Single Phase Baseline](https://docs.ditronix.net/projects/ipem-s3-ai/Jumper-Configurations)
- [Split Phase Baseline](https://docs.ditronix.net/projects/ipem-s3-ai/Jumper-Configurations)
- [Three Phase Baseline](https://docs.ditronix.net/projects/ipem-s3-ai/Jumper-Configurations)
- [Three Phase Plus Neutral](https://docs.ditronix.net/projects/ipem-s3-ai/Jumper-Configurations)
