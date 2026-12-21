## Battery connector J1 (BAT)

Viewed in the same orientation as the board graphic: **left = pin 2, battery + / VBAT**; **right = pin 1, battery - / GND**. Do not use the connector's metal mounting pads as electrical battery contacts.

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-DS3231SN-RTC-and-Battery.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-DS3231SN-RTC-and-Battery.png" alt="RTC battery connector polarity" width="2000" /></a>

The board does not charge the RTC battery. Verify the battery lead's polarity before connecting it.
The **IPEM S3-AI** includes an Analog Devices / Maxim DS3231SN RTC.

* Extremely Accurate Real Time Clock
* Compensates for Leap-Years
* Battery Back Up Option
* Integrated Temperature Compensated Built-in 32 kHz Crystal Oscillator
* I2C Commands
* Supported by Various Libraries

The DS3231 can optionally have a battery connected to the RTC connector in order to maintain Date/Time when power is interrupted.

It includes clocks, timers, and alarms which is ideal when data logging and time stamping.

Temperature sensor which can be read using a library

Alarms can be used for periodic tasks, or one-time alerts.

### Datasheet

[DS3231 Datasheet](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Documents/Datasheets/DS3231SN%20Accurate%20RTC%20Datasheet.pdf)

### I2C

Control of the DS3231 is via I2C.  The address is 0x68.

### GPIO

The /INT-SQW output, from the DS3231 Pin 3, is connected to GPIO41.  This is pulled HIGH by default.

This outputs primary function is an Active LOW Interrupt output which the timekeeping registers can activate if the alarm is enabled.


### Battery Backup

You may optionally connect a 3V coin cell battery such as a CR2032.  

The battery connector is a JST-BM02B-SRSS-TB(LF)(SN).  This is the same type (JST SH), such as used on the Raspberry Pi 5.  This is a 1mm x 2.




## Related board reference

[Board devices and functions](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) explains the fitted devices, their purpose, interfaces, and relevant firmware drivers.
