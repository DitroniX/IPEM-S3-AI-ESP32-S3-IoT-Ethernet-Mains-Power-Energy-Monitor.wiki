# Jumper Configurations

**Jumpers are supplied with the board.** These removable links fit the board's 2 mm pitch headers. On a three-pin header, one jumper selects either pins 1-2 or pins 2-3. Disconnect all power sources before changing any setting.

## On this page

[Jumper groups](#jumper-groups) · [Board power](#board-power) · [Single phase](#single-phase) · [Split phase](#split-phase) · [Three phase](#three-phase) · [3P + N](#three-phase-with-neutral-current-measurement) · [CT / Rogowski](#ct-and-rogowski-selection) · [Power / SPI / DMA](#metering-power-and-interface-modes) · [ADC range](#adc-range) · [OneWire / OPTO / PWM](#onewire-and-optopwm) · [RS485 termination](#rs485-termination) · [Configuration graphics](#configuration-graphics) · [Related guides](#related-illustrated-guides)

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Images/IPEM-S3AI-Jumper-Reference.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Images/IPEM-S3AI-Jumper-Reference.png" alt="Example of a removable jumper" width="200" /></a>

## Jumper groups

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-Jumper-Groups-Overview.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-Jumper-Groups-Overview.png" alt="Jumper groups overview" width="2000" /></a>

Use the detailed sections below for the selected operating configuration. The board has one ATM90E36A, with one PM0/PM1 pair; SIX dual-bank instructions do not apply.

## Board power

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-DC-and-AC-Board-Power.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-DC-and-AC-Board-Power.png" alt="AC DC USB and PoE power options" width="2000" /></a>

Fit JP34 only when AC1 should also feed board power. Powering the board from a sensing transformer can load that reference and affect phase balance; see [AC or DC Powering](https://docs.ditronix.net/projects/ipem-s3-ai/AC-or-DC-Powering).

## Single phase

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-Single-Phase-Baseline.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-Single-Phase-Baseline.png" alt="Single-phase baseline" width="2000" /></a>

Use isolated AC on AC1 and fit the illustrated JP32/JP33 sharing links. Select the current inputs required for that phase and configure/calibrate firmware for the installed sensors.

## Split phase

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/bf2b2cb002c0d7e3d95cfc8c92d6bb48fe29b989/Documents/Jumpers/IPEM-S3AI-Split-Phase-Baseline.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/bf2b2cb002c0d7e3d95cfc8c92d6bb48fe29b989/Documents/Jumpers/IPEM-S3AI-Split-Phase-Baseline.png" alt="Split-phase baseline" width="2000" /></a>

Use AC1 and AC3 references, remove JP32/JP33, use CT1 and CT3, and fit all six designated split-phase links. The illustrated unused channels do not receive CT selector jumpers.

## Three phase

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-Three-Phase-Baseline.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-Three-Phase-Baseline.png" alt="Three-phase baseline" width="2000" /></a>

Use independent AC1, AC2 and AC3 references, remove the voltage-sharing links and match CT1/2/3 to the correct phases.

## Three phase with neutral-current measurement

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-Three-Phase-Plus-Neutral.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-Three-Phase-Plus-Neutral.png" alt="Three-phase plus neutral-current baseline" width="2000" /></a>

The fourth current input measures neutral current. It does not provide a fourth voltage reference.

## CT and Rogowski selection

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-CT-and-Rogowski-Selection.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-CT-and-Rogowski-Selection.png" alt="Per-channel CT and Rogowski settings" width="2000" /></a>

Each used current channel has four selectors: set all four jumpers for that channel's sensor type. The illustrated current-output CT uses pins 1-2; the raw Rogowski option uses pins 2-3 with the corresponding metering integrator/firmware configuration. Channels can use different sensor types, for example CT on channel 1 and Rogowski on channel 2. Match polarity and calibrate each input.

## Metering power and interface modes

Normal measurement uses PM0/JP14 and PM1/JP17 both High, pins 1-2. See [power-mode troubleshooting](https://docs.ditronix.net/projects/ipem-s3-ai/Power-Mode-Error---Not-Correct-Data-from-ATM90E36A).

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-ATM90E36A-DMA-Mode.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-ATM90E36A-DMA-Mode.png" alt="SPI and DMA selection" width="2000" /></a>

JP9 uses pins 2-3/Low for normal SPI or 1-2/High for DMA. DMA needs compatible capture firmware and coordinated bus-role switching; see [DMA mode](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Mode).

## ADC range

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-ADC-Input-Selection.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-ADC-Input-Selection.png" alt="ADC input selection" width="2000" /></a>

[ADC Input](https://docs.ditronix.net/projects/ipem-s3-ai/ADC-Input) explains JP4, the A/B ranges and the signal terminal connections.

## OneWire and OPTO/PWM

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-OneWire-Baseline.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-OneWire-Baseline.png" alt="OneWire baseline" width="2000" /></a>

For OneWire, JP2/JP3 use 1-2 and JP35 is removed. OUT1 is GPIO39; OUT2 provides 3V3 sensor power. See [OneWire](https://docs.ditronix.net/projects/ipem-s3-ai/OneWire) for the external pull-up and probe wiring.

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-OPTO-and-PWM-Options.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-OPTO-and-PWM-Options.png" alt="OPTO and PWM configuration" width="2000" /></a>

For OPTO, JP2/JP3 use 2-3 and JP35 is fitted. See [OPTO and PWM Output](https://docs.ditronix.net/projects/ipem-s3-ai/OPTO-and-PWM-Output) for both settings and output ratings.

## RS485 termination

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-RS485-End-of-Line.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-RS485-End-of-Line.png" alt="RS485 termination" width="2000" /></a>

JP1 supplies 120-ohm end-of-line termination. See [RS485 Interface and Termination](https://docs.ditronix.net/projects/ipem-s3-ai/RS485-Interface-and-Termination); use the separate [DMX guide](https://docs.ditronix.net/projects/ipem-s3-ai/DMX-Lighting-Control) for DMX line layout.

[Board devices and functions](https://docs.ditronix.net/projects/ipem-s3-ai/Board-Devices-and-Functions) · [Schematic diagrams](https://docs.ditronix.net/projects/ipem-s3-ai/Schematic-Diagrams) · [Expansion ports and pinouts](https://docs.ditronix.net/projects/ipem-s3-ai/Expansion-Ports-and-Pinouts)

## Configuration graphics

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-Terminal-Block-Overview.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-Terminal-Block-Overview.png" alt="IPEM S3-AI Terminal Block Overview" width="2000" /></a>



## Related illustrated guides

- [DMX Lighting Control](https://docs.ditronix.net/projects/ipem-s3-ai/DMX-Lighting-Control)
- [Power Mode Troubleshooting](https://docs.ditronix.net/projects/ipem-s3-ai/Power-Mode-Error---Not-Correct-Data-from-ATM90E36A)
