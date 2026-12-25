# ATM90E36A DMA Mode — Basics

[View the measured waveform comparisons](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Waveform-Comparisons): CT1 load on, then USB power with the AC-to-rectifier feed disconnected. Includes plots and downloadable data.

**New to the tools?** Follow [Computer Setup](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Computer-Setup) for Windows installation, Mac differences, the ZIP download and your first SPI check. It distinguishes computer terminal commands from board commands.

[DMA examples and testing](ATM90E36A-DMA-Examples) · [DMA firmware and PC tools](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/Code/DMA/) · [Home Assistant / ESPHome](https://docs.ditronix.net/projects/home-assistant/DMA-with-IPEM-S3-AI)

## What is DMA?

DMA means **Direct Memory Access**. In a microcontroller, DMA can move peripheral data into memory with less CPU involvement. The ATM90E36A uses the name DMA for its **raw ADC waveform output**: it becomes the SPI master and sends samples to a receiving controller.

On the IPEM S3-AI, normal SPI gives the ESP32-S3 access to calculated meter registers such as RMS voltage, current, frequency and power. DMA gives the receiving application a stream of individual voltage and current samples for waveform viewing, custom processing and research. The receiver still needs suitable firmware, buffers, decoding and calibration.

The ATM's waveform-output mode and the ESP32's own receive DMA are two related but distinct functions. Moving JP9 alone does not configure the ESP32 receiver or create a complete waveform application.

## Getting going: power mode first, then JP9

1. **Disconnect all supplies** before changing jumpers: USB, PoE and any external AC/DC source.
2. Set **PM0 / JP14 High and PM1 / JP17 High**, using the **bottom pair, pins 1-2, on both PM headers** (pin 1 is at the bottom). This is **Normal mode**, identified by the board's Normal-mode markings. Check both links, not just one.
3. For the switchable example, **remove JP9 completely**. Leave all three pins exposed: no pair bridged, and no shunt parked across two pins.
4. Reconnect the established isolated low-voltage sensing fixture and USB. Begin with the CT load off.
5. Continue to [DMA Examples and Testing](ATM90E36A-DMA-Examples) to upload `dma_switchable`, prove register access and capture samples.

PM0 and PM1 select the ATM's **power/measurement mode**. JP9 selects its **SPI/DMA interface mode**. These are separate settings. See [Power Mode Troubleshooting](Power-Mode-Error---Not-Correct-Data-from-ATM90E36A) for the existing illustrated power-mode guide.

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/7795d75546a84eb945e72647a29a86c2eee53834/Documents/Jumpers/IPEM-S3AI-GPIO42-SPI-DMA.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/7795d75546a84eb945e72647a29a86c2eee53834/Documents/Jumpers/IPEM-S3AI-GPIO42-SPI-DMA.png" alt="IPEM S3-AI board: JP9 completely removed for GPIO42 control; PM0 and PM1 both High, Normal mode, pins 1-2" width="2000" /></a>

## JP9 interface-mode selection — visual guide

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/7795d75546a84eb945e72647a29a86c2eee53834/Documents/Jumpers/IPEM-S3AI-JP9-Mode-Selection.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/7795d75546a84eb945e72647a29a86c2eee53834/Documents/Jumpers/IPEM-S3AI-JP9-Mode-Selection.png" alt="JP9 visual table: pins 2-3 Low for fixed SPI; pins 1-2 High for fixed DMA; all three pins open for GPIO42-controlled switching" width="2000" /></a>

**The headers have different orientations in the board view.** JP9 has pin 1 at the top in its visual table. PM0/PM1 have pin 1 at the bottom: their bottom pairs (pins 1-2) select High / Normal. The PCB line bars mark the default jumper positions. GPIO-controlled switching is an intentional departure from the fixed SPI default: JP9 is removed completely. In fixed SPI, the ESP32 is master and the ATM is slave. In fixed DMA, the ATM is master and the ESP32 receives. With JP9 removed, firmware selects either role using GPIO42. The modes operate in sequence; they do not run simultaneously on the same bus.

**Never drive GPIO42 against a fitted JP9 shunt.** For GPIO-controlled switching, the shunt must be completely removed. The guide's standalone jumper photograph represents the removed shunt, not a link to fit on JP9.

## How switching works

With GPIO42 Low, the ESP32 reads and writes ATM registers and configures the required waveform channels and format. It then releases its SPI master pins and prepares its SPI slave receiver. GPIO42 goes High and the ATM starts transmitting. To return, firmware brings GPIO42 Low, waits for the current frame to finish, and restores register access.

Only one device may drive the bus as master at a time. Other devices sharing the metering SPI bus must remain deselected. The W5500 Ethernet controller uses a separate SPI bus.

## What will you get?

The ATM provides seven waveform inputs: three voltage and four current channels, including neutral current. Selected channels are interleaved at a nominal **8,000 sample groups per second**. More channels increase the amount of data per group; they do not increase that sample cadence.

Raw samples are signed ADC counts. They are not automatically calibrated volts or amps, and waveform streaming does not identify appliances by itself. An unloaded current input normally has a small noise floor. The [advanced examples](ATM90E36A-DMA-Examples) show real bench output, a voltage waveform, measured rates and the receiver's practical format limits.

## What data can be obtained?

The ATM's registers and raw waveform stream provide a broad starting point:

- **Voltage and current waveforms:** individual signed samples for the selected three voltage and four current inputs.
- **RMS voltage/current and frequency:** calculated meter registers, plus host-side estimates from a capture.
- **Real, reactive and apparent power:** metering-register values; appropriately calibrated waveform processing can also estimate power.
- **Power factor and phase angle:** meter parameters and comparisons of corresponding voltage/current channels.
- **Import/export energy:** accumulation through the appropriate meter registers, or illustrative integration of calibrated power over a known capture interval.
- **Harmonics and distortion:** ATM DFT/THD-related registers and host-side spectral analysis. The PC example estimates voltage harmonics 1–15 from the saved waveform.
- **Neutral current and phase comparisons:** inspect neutral current and compare correctly wired, calibrated channels for imbalance.
- **Events and waveform changes:** the ATM's sag, phase-loss and warning functions, alongside application-specific event detection from saved samples.

These are capabilities of the metering IC or possible host processing, not a claim that every item is implemented and validated in the example. Current examples demonstrate register RMS/frequency, waveform capture, raw RMS, a frequency estimate and illustrative voltage harmonics. Optional PC power estimates require user-supplied calibration. Wider register examples, calibrated load measurements and event processing can be added as development continues.

## Further reading

- [DMA Examples and Testing](ATM90E36A-DMA-Examples)
- [Canonical S3 DMA firmware, ESPHome variants and PC tools](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/Code/DMA/)
- [DMA with Home Assistant and ESPHome](https://docs.ditronix.net/projects/home-assistant/DMA-with-IPEM-S3-AI)
- [Jumper configurations](Jumper-Configurations), [GPIO pin matrix](GPIO-Pin-Matrix), [ATM90E36A registers](ATM90E36A-Registers)
- [Microchip ATM90E36A datasheet](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf), SPI/DMA interface sections 4.2–4.3

The editable two-page [Visio master](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Documents/Jumpers/Source/IPEM-S3AI-GPIO42-SPI-DMA.vsdx) retains the original board photograph. PNGs are exported and then masked using the established artwork workflow.

[Measured waveform comparisons](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Waveform-Comparisons) · [Understanding and adapting the commented code](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/Code/DMA/WIP/docs/_files/CODE_TOUR.md/)
