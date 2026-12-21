# ATM90E36A DMA Mode

DMA means **Direct Memory Access**. On the ATM90E36A, DMA mode provides a raw ADC waveform stream over SPI. The metering IC becomes the SPI master and sends samples to a receiving host microcontroller. This differs from an ESP32 peripheral's own DMA transfer mechanism; selecting the board jumper alone does not configure an ESP32 capture application.

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-ATM90E36A-DMA-Mode.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-ATM90E36A-DMA-Mode.png" alt="Normal SPI and DMA waveform-streaming modes" width="2000" /></a>

## Normal SPI versus DMA

| Mode | SPI master | SPI slave | Information transferred |
|---|---|---|---|
| Normal SPI | ESP32-S3 host | ATM90E36A | Host-requested register reads and writes, including calculated RMS voltage, current and power |
| DMA waveform streaming | ATM90E36A | Receiving host | Raw ADC waveform samples from the configured channels |

The metering ADC has seven waveform channels: three voltage and four current channels, including neutral current. DMA can stream the configured channels for waveform capture and custom processing. The data is raw sample data, not a ready-made calibrated RMS or power result. The host must interpret the stream, apply the appropriate scaling and process or store the samples.

This can support waveform inspection, custom signal processing and non-intrusive load monitoring (NILM) research. It does not automatically perform appliance identification or supply a completed NILM application.

## JP9 interface-mode selection

- **Normal SPI: JP9 pins 2-3, Low.** Use this for normal register-based metering firmware.
- **DMA: JP9 pins 1-2, High.** Use only with firmware designed to receive the waveform stream.
- Fit **one jumper** to the selected pair. The vertical illustration matches the physical header orientation shown on the board.

JP9 changes the metering IC's interface mode. It is separate from PM0/PM1 power-mode selection. Changing JP9 does not configure the stream format, receiving SPI peripheral or buffering software.

## Firmware and startup considerations

Configure the ATM90E36A DMA controls while it is still accessible in normal SPI mode, following its datasheet's entry sequence. The transition must coordinate the receiving host and the interface-mode signal. Once the metering IC is transmitting as SPI master, the ESP32 must not continue driving that bus as a master.

S3 routes ATM_DMA to GPIO42 as well as JP9. A fitted jumper fixes the mode line High or Low; **do not configure GPIO42 to drive against that jumper**. The intended hardware/firmware mode-control method must be decided before powering the board. Disconnect power before moving a physical jumper.

The receiving application must handle SPI-slave capture, channel selection, sample format, timing, buffers and sustained throughput. The metering SPI bus also connects to other board functions, so their chip-select states and firmware use must be coordinated rather than allowing competing bus masters.

No tested DMA capture firmware is supplied by this documentation change. The graphic explains the hardware mode selection and bus roles; use the ATM90E36A datasheet and the selected capture project's README for the implementation.

## Related documentation

- [NILM overview](https://docs.ditronix.net/projects/ipem-s3-ai/Non-intrusive-load-monitoring-(NILM))
- [Jumper configurations](https://docs.ditronix.net/projects/ipem-s3-ai/Jumper-Configurations)
- [ATM90E36A registers](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-Registers)
- [GPIO pin matrix](https://docs.ditronix.net/projects/ipem-s3-ai/GPIO-Pin-Matrix)
- [Board devices and functions](https://docs.ditronix.net/projects/ipem-s3-ai/Board-Devices-and-Functions)
- [Schematic diagrams](https://docs.ditronix.net/projects/ipem-s3-ai/Schematic-Diagrams)



## Related illustrated guides

- [Power Mode Troubleshooting](https://docs.ditronix.net/projects/ipem-s3-ai/Power-Mode-Error---Not-Correct-Data-from-ATM90E36A)
