The **IPEM S3-AI** includes a 24C64 (P24C64C), EEPROM

* P24C64C
* 64 kbit EEPROM
* Internally Organized as 8,192 x 8
* 32 byte Page Write Mode
* Automatic Erase Before Write Operation
* Partial Page Write Operation Allowed
* Parameter Settings
* Logging
* I2C Commands
* Supported by Various Libraries
* Package DFN-8-EP(3x2)

### Datasheet

[P24C64C Datasheet](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/AT24C32-64%20EEPROM%20Datasheet.pdf)

### I2C

Control of the 24C64 is via I2C using standard EEPROM libraries.  The address is 0x50.

 * Hex 0x49 (73)	 ADS1115 16-bit ADC
 * Hex 0x4A (74)	 TMP102 Temperature Sensor
 * Hex 0x50 (80)	 EEPROM
 * Hex 0x58 (88)	 EEPROM (Reserved Address)
 * Hex 0x68 (104) DS3231 RTC







## Related board reference

[Board devices and functions](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) explains the fitted devices, their purpose, interfaces, and relevant firmware drivers.
