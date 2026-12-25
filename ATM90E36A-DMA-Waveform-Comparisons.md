# DMA waveform comparisons

[DMA Basics](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Mode) · [Examples and Testing](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Examples) · [Commented code guide](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/Code/DMA/WIP/docs/_files/CODE_TOUR.md/)

These are physical I1/V1 captures from the same first board, running firmware **0.1.0-wip.1**. The original example has the CT load off. Two further captures show CT1 with a load, before and after the user disconnected the AC feed to the rectifier while powering the board from USB.

**The CT1-monitored load and the voltage transformer's secondary load are different things.** In the final arrangement, the user confirmed USB 5 V powers the board and AC feeds only the ATM90E36A sensing path. The rectifier-link designator was not supplied, so this result is not an instruction to remove an unidentified jumper.

## What was measured

Both additional runs used `wave pair 4 1`: I1/V1, divider 4, 32-bit slots, a requested one-second capture and local diagnostics. Each saved the first 1,600 accepted frames, covering a nominal 0.2 seconds. SPI read/write/restore passed before and after each capture.

| Result | CT1 load on, before rectifier-feed disconnection | USB power, AC rectifier-feed disconnected |
|---|---:|---:|
| Accepted frames in full capture | 8,012 | 8,012 |
| Measured receive rate | 8,000.423 frames/s | 8,000.367 frames/s |
| Short frames / padding errors | 0 / 0 | 0 / 0 |
| SPI restoration | Passed | Passed |
| V1 AC RMS in saved preview | 2,043,172 counts | 2,082,888 counts |
| I1 AC RMS in saved preview | 19,899 counts | 19,890 counts |
| Voltage-frequency estimate | 50.079 Hz | 49.969 Hz |
| Illustrative voltage THD, orders 2-15 | 7.03% | 5.56% |

Receive metrics cover the full capture; RMS/frequency/harmonic estimates use its saved preview. These are **uncalibrated raw counts and finite-record estimates**, not certified V/A/THD or power measurements. Load type/rating and CT polarity were not established. Zero detected framing errors do not independently prove ADC sample continuity.

## Original example: CT load off

![Original voltage waveform and unloaded CT1 noise](https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Code/DMA/WIP/examples/MEASURED_serial_waveform.png)

I1 is dominated by unloaded noise. Its vertical scale is separate from the much larger voltage counts.

## CT1 load switched on

![Measured CT1 load-on current and voltage waveforms](https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Code/DMA/WIP/examples/MEASURED_loaded_ct1_waveform.png)

I1 now shows a repeating current waveform. Relative polarity depends on the CT and voltage reference; this plot does not establish calibrated power or power factor.

[View/download raw loaded CSV](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/Code/DMA/WIP/examples/_files/MEASURED_loaded_ct1_waveforms.csv/) · [Capture conditions and results](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/Code/DMA/WIP/examples/_files/MEASURED_loaded_ct1_metadata.json/)

## USB power, AC rectifier-feed link disconnected

![Measured current and voltage with USB power and rectifier feed disconnected](https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Code/DMA/WIP/examples/MEASURED_adc_only_usb_waveform.png)

The voltage crest appears smoother and more symmetrical, with residual distortion. The change suggests testing the rectifier connection's influence, but these sequential records do not establish a cause or rule out changes in the supply and sensing path.

[View/download raw sensing-only CSV](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/Code/DMA/WIP/examples/_files/MEASURED_adc_only_usb_waveforms.csv/) · [Capture conditions and results](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/Code/DMA/WIP/examples/_files/MEASURED_adc_only_usb_metadata.json/)

## Compare the voltage shape

![V1 shape comparison before and after rectifier-feed disconnection](https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Code/DMA/WIP/examples/MEASURED_rectifier_feed_comparison.png)

For this illustration only, each trace is aligned to a positive-going zero crossing and divided by its own AC RMS. This removes amplitude differences to compare shape; the downloadable CSV values are unchanged.

## What remains to establish

Voltage distortion is visible. Its cause is unconfirmed; transformer and sensing-path comparisons will continue during phase-two testing. Saturation, construction or price must not be presented as a diagnosis from these plots.

Genuine supply distortion is useful measurement information. Distortion introduced by a sensing transformer or input circuit can affect accuracy. A reference measurement and repeatable comparisons are needed to distinguish them and quantify any error.
