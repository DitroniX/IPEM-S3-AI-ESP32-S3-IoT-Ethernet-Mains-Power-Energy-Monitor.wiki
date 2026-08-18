Configuration and setup of the **IPEM S3-AI** to **Arduino IDE** is straight forward.

### Configuration

The Arduino IDE does not auto detect the connected board but easily allows you to manually set the board.


### COM Serial Port Monitor

_NB. A super Windows utility can be found [here](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/COM-Serial-Port-Monitor), which will automatically monitor the com serial port(s) and display any changes._

### Powering the Board

The **IPEM S3-AI** board maybe powered from either USB, so simply connect your board.  

You may also power the board from the external DC input 5-20V, and safely plug in the USB at the same time.   These are all diode protected.

### Connect the Board

Use the Type C USB.  This is connected to the on-board UART.  The port will provide both a COM port and allow you to display the serial print output with Arduino IDE.

![ESP32S3 Dev Module](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Arduino%20S3.png)


### Select the Board

Set the BOARD to any **ESP32-S3**.  Example board options include:
	 
  - Set the BOARD to Use ESP32S3 Dev Module (or similar).
  - You can also set the BAUD rate up to 921600 to speed up flashing.
  - The SDK does NOT need external power to flash.  It will take Power from the USB 5V.
  - The Serial Monitor is configured for BAUD 115200

### Good to start coding

You are now ready to start flashing existing code examples, or developing your own.

