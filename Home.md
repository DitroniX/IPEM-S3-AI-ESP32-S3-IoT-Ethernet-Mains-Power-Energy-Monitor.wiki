# IPEM S3-AI

[DMA Computer Setup](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Computer-Setup) — install the tools, download the examples and run the first SPI check.

**IPEM S3-AI** monitors mains voltage, current, power and energy for home, solar and industrial projects, combining an ESP32-S3, CT or Rogowski sensor inputs, Ethernet, Wi-Fi and isolated PoE.

<!-- ditronix-guide-links -->
## Find a guide

[Getting started](https://docs.ditronix.net/projects/ipem-s3-ai/ABC-of-Set-Up-and-Configuration) · [Jumper settings](https://docs.ditronix.net/projects/ipem-s3-ai/Jumper-Configurations) · [FAQ](https://docs.ditronix.net/projects/ipem-s3-ai/FAQ) · [Board devices](https://docs.ditronix.net/projects/ipem-s3-ai/Board-Devices-and-Functions) · [Board updates](https://docs.ditronix.net/projects/ipem-s3-ai/Updates) · [Discussions](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/discussions)
<!-- /ditronix-guide-links -->

## Board at a glance

| What it offers | Details |
| --- | --- |
| Power and energy monitoring | ATM90E36A metering, with jumper configurations for single-phase, split-phase and three-phase installations. |
| Current sensors | Four current inputs for CT clamps or Rogowski coils, with per-channel selection. |
| Networking | W5500 Ethernet on a dedicated SPI bus, plus ESP32-S3 Wi-Fi and Bluetooth LE. |
| Power options | USB, external AC/DC input or isolated Power over Ethernet. |
| Interfaces and control | RS485, ADS1115 ADC inputs, expansion headers and jumper-selected OPTO/PWM or OneWire operation. |
| Time and storage | DS3231SN real-time clock with optional battery backup, plus a microSD socket. |
| Development | Arduino examples and PlatformIO projects for testing, custom firmware and integration. |

## Production board

<p class="board-photos">
<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Images/IPEM%20S3-AI%20SDK%20Board.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Images/IPEM%20S3-AI%20SDK%20Board.png" alt="IPEM S3-AI production board - component side" width="420"></a>
<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Images/IPEM%20S3-AI%20SDK%20Board%20Bottom.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Images/IPEM%20S3-AI%20SDK%20Board%20Bottom.png" alt="IPEM S3-AI production board - underside" width="240"></a>
</p>

Component side and underside of the black production board. Select either photo for the full-size view.

## Hardware and setup

[Board devices and functions](Board-Devices-and-Functions) explains the fitted devices, interfaces and firmware references.

[Graphical board overview and printable PDF](Board-Devices-and-Interfaces-Diagram) · [Schematic diagrams](Schematic-Diagrams) · [Expansion ports and pinouts](Expansion-Ports-and-Pinouts)

[CT Clamps](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) · [Rogowski Coils](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils) · [ATM90E36A firmware example values](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values)

<details>
<summary>Product overview and DIN enclosure</summary>

![IPEM S3-AI product overview](https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Images/IPEM%20S3-AI%20-%20Overview.png)

![IPEM S3-AI DIN enclosure](https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Images/IPEM%20S3-AI%20-%20DIN%20Enclosure.png)

</details>

## DMA learning examples

[DMA Basics and visual setup](ATM90E36A-DMA-Mode) · [DMA Examples and Testing](ATM90E36A-DMA-Examples) · [Canonical DMA code](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/Code/DMA/) · [Home Assistant / ESPHome](https://docs.ditronix.net/projects/home-assistant/DMA-with-IPEM-S3-AI)

[Measured waveform comparisons](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Waveform-Comparisons) · [Understanding and adapting the commented code](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/Code/DMA/WIP/docs/_files/CODE_TOUR.md/)

## Board testing

See the [Board under test guide](https://docs.ditronix.net/projects/ipem-s3-ai/Board-Under-Test) for the bench photograph, functional checks and Bring-Up Test firmware.
