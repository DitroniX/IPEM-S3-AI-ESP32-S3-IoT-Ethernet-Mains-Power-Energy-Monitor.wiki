The **IPEM S3-AI** includes a Texas Instruments TMP102.

* Digital Temperature Sensor
* Accuracy 0.5°C (–25°C to +85°C)
* Low Quiescent Current (10uA)
* Resolution 12bit
* I2C Commands
* Supported by Various Libraries

### Datasheet

[TMP102 Datasheet](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/TMP102%20Temperature%20Sensor%20Datasheet.pdf)

### I2C

Control of the TMP102 is via I2C.  The address is 0x4A.

 * Hex 0x49 (73)	 ADS1115 16-bit ADC
 * Hex 0x4A (74)	 TMP102 Temperature Sensor
 * Hex 0x50 (80)	 EEPROM
 * Hex 0x58 (88)	 EEPROM (Reserved Address)
 * Hex 0x68 (104)	 DS3231 RTC
## Related board reference

[Board devices and functions](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) explains the fitted devices, their purpose, interfaces, and relevant firmware drivers.
