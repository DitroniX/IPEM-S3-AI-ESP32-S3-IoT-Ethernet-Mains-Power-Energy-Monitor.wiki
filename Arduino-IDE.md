Configuration and setup of the **IPEM S3-AI** to **Arduino IDE** is straight forward.

### Configuration

The Arduino IDE does not auto detect the connected board but easily allows you to manually set the board.


### COM Serial Port Monitor

_NB. A super Windows utility can be found [here](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/COM-Serial-Port-Monitor), which will automatically monitor the com serial port(s) and display any changes._

### Powering the Board

The **IPEM S3-AI** board maybe powered from either USB, so simply connect your board.  

You may also power the board from the external DC input 5-20V, and safely plug in the USB at the same time.   These are all diode protected.

### Connect the Board

Select the COM Serial port and then Search the ESP32-S3 device.

Normal use is the right hand Type C USB.  This is connected to the on-board UART.  The port will provide both a COM port and allow you to display the serial print output with Arduino IDE.

### Select the Board

Set the BOARD to any **ESP32-S3**.  Example board options include:
	 
 1. ESP32S3 Dev Board


### Good to start coding

You are now ready to start flashing existing code examples, or developing your own.

