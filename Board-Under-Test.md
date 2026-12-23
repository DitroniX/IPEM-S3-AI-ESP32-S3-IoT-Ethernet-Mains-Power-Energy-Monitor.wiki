# IPEM S3-AI board under test

The Bring-Up Test checks the assembled board in a repeatable way, reporting which functions passed, failed or were skipped. It also demonstrates how the ESP32-S3 works with the ATM90E36A energy meter and the board's peripheral devices.

<p class="board-photos"><a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Images/IPEM%20S3-AI%20SDK%20Under%20Test.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Images/IPEM%20S3-AI%20SDK%20Under%20Test.png" alt="IPEM S3-AI on the test bench with an external OLED showing the bring-up result and live measurements" width="320"></a></p>

*Bench setup with an external OLED displaying the overall result and live voltage/current readings. Click the photograph to open the original in a new tab.*

## Why board testing matters

Testing individual devices and their connections helps separate hardware, wiring, configuration and firmware issues before building a larger application. A recorded report provides a useful baseline when changing sensors, firmware or external peripherals. A successful bring-up run is a functional check; it does not replace measurement calibration or application-specific validation.

## What the bring-up firmware checks

The current firmware README documents the following automated checks:

| Area | Functional check |
| --- | --- |
| ATM90E36A metering | SPI configuration read-back and checksum flags; reports voltage, current, frequency and die temperature. |
| ADS1115 | Samples VIN and ADC1–ADC3, reporting raw and scaled readings. |
| TMP102 | Reads PCB temperature. |
| EEPROM | Reads eight bytes without changing stored data. |
| DS3231SN RTC | Checks that seconds advance and reports oscillator-stop status. |
| W5500 Ethernet | Checks DHCP and gateway replies when enabled and connected. |
| OneWire | Checks a connected DS18B20 probe's ROM and scratchpad CRCs when enabled. |
| microSD | Writes, reads, verifies and removes a temporary test file; the optional display-panel slot is separately enabled. |

The firmware reports **PASS**, **FAIL** or **SKIP**. Skipped checks are excluded from the overall verdict, so review the individual results rather than relying only on the headline. Zero meter readings can be expected on a USB-only bench without measurement inputs.

## Fixtures and manual checks

Some functions need connected peripherals or a dedicated fixture. Follow the firmware README and BoardConfig.h for the matching board revision and enabled tests. Manual checks include the OLED display, LED heartbeat, USER and RESET buttons, RS-485 reception, power-input operation including PoE, RTC battery retention, USB, Wi-Fi/Bluetooth and expansion connectors. These are outside the automated verdict.

Use the documented sensor and isolated input arrangements when checking measurements. Confirm calibration against a known reference when sensors or input arrangements change.

## Use the examples in your own project

The source separates board configuration, metering, sensor, Ethernet and fixture tests. This makes it useful both as a diagnostic starting point and as working examples of reading devices, checking communications, presenting results and handling optional hardware. Start with one interface, confirm its result, then build up your application.

## Firmware and related guides

- [Bring-Up Test: source, setup, fixture requirements and captured output](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/Code/PlatformIO/IPEM%20S3-AI%20ESP32-S3%20Bring%20Up%20Test/)
- [All S3 firmware and examples](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/)
- [Board devices and functions](https://docs.ditronix.net/projects/ipem-s3-ai/Board-Devices-and-Functions)
- [Jumper configurations](https://docs.ditronix.net/projects/ipem-s3-ai/Jumper-Configurations)
- [GPIO pin matrix](https://docs.ditronix.net/projects/ipem-s3-ai/GPIO-Pin-Matrix)
- [Schematic diagrams](https://docs.ditronix.net/projects/ipem-s3-ai/Schematic-Diagrams)

---

DitroniX Ltd · [ditronix.net](https://ditronix.net)
