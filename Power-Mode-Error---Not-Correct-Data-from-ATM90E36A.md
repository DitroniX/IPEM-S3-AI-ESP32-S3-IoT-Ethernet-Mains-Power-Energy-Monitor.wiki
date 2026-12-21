# Power Mode Error - Not Correct Data from ATM90E36A

If the metering IC is in a reduced-power mode, normal measurements may be unavailable. Check the two power-mode jumpers as part of troubleshooting; an invalid register value alone does not establish the cause.

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-Power-Mode-Troubleshooting.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-Power-Mode-Troubleshooting.png" alt="S3 power-mode jumper checks" width="2000" /></a>

## Normal measurement setting

- **PM0 / JP14: pins 1-2, High.**
- **PM1 / JP17: pins 1-2, High.**
- Both jumpers must select High for normal mode. The S3 does not have the two metering banks or two PM pairs used by IPEM SIX.

## Check the board

1. Disconnect every power source, including USB and PoE.
2. Locate JP14 and JP17 using the graphic. Check that both jumpers bridge pins 1-2 rather than leaving a pin open.
3. For ordinary firmware, check **JP9 is on pins 2-3, Low, for normal SPI**. JP9 selects the communication mode; it is separate from PM0/PM1.
4. Restore power and initialise the metering IC using the appropriate S3 firmware.
5. Verify communication and readings. If still invalid, check supply rails, reset, chip select, SPI pin configuration and firmware compatibility before changing calibration.

## Power-mode truth table

The order below is PM1, then PM0.

| PM1 | PM0 | ATM90E36A mode |
|---|---|---|
| High | High | Normal |
| High | Low | Partial measurement |
| Low | High | Detection |
| Low | Low | Idle |

Reduced-power modes require intentional firmware support. Do not select them as an attempted fix for incorrect normal-mode data.

## Invalid or all-ones reads

Repeated 0xFFFF reads can also result from a failed SPI transaction, incorrect chip select, absent power, reset state or an incompatible firmware configuration. Treat them as a symptom, not proof of a PM jumper fault. SIX-specific status-register examples and expected hexadecimal values must not be copied into the S3 procedure without checking the ATM90E36A register definitions.

## Related guides

- [Jumper configurations](https://docs.ditronix.net/projects/ipem-s3-ai/Jumper-Configurations)
- [Board devices and functions](https://docs.ditronix.net/projects/ipem-s3-ai/Board-Devices-and-Functions)
- [GPIO pin matrix](https://docs.ditronix.net/projects/ipem-s3-ai/GPIO-Pin-Matrix)
- [Schematic diagrams](https://docs.ditronix.net/projects/ipem-s3-ai/Schematic-Diagrams)
- [ATM90E36A registers](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-Registers)
