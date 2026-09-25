
# Welcome to the **IPEM S3~Ai** FAQ

![IPEM S3-AI](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20S3-A3%20PreProduction%20Top.jpg)  

## What Voltage range can the board can be powered from?

IPEM S3~Ai can be powered from a voltage range, 5V through to 20V, with an absolute maximum voltage of 35V DC, or RMS AC.

## Are all current inputs to the ATM90E36A available.

Yes, all FOUR current inputs are available from the terminal blocks.  So I1, I2, I3 (for the 1, 2 or 3 phases), and I4 (which is neutral on three phase).

## Does the ATM90E36A share its SPI port?

Not in the default board use case, so allowing the ATM to operate at full DMA mode.  

A caveat is that the SPI expansion port and MicroSD are on the same SPI bus.

## Does the Ethernet share its SPI port?

No.  The Ethernet W5500 is on its own SPI port.

## If using three phase, can the three AC sense inputs still be used to power the board?

Yes, AC1 can be used to both allow AC sense and power the board.  

The ideal norm, would be to have a separate DC supply for the board, when measuring three phase.  However, you may still use AC1 but adjust the UgainA register slightly to compensate for the load.

## Can I control the ATM DMA from a GPIO?

Yes, the ATM DMA Pin 36, is connected to the ESP32_S3 GPIO 42.

If you are going to control externally, then you can put the DMA configuration jumper in 'DMA' mode (High), so pin 36 has a default pull up, or just remove the jumper and control from the ESP32_S3 GPIO 42.

## Is the EEPROM on the SPI bus?

No, the EEPROM is on the I2C bus.

## Is the RS-485 on its own UART, or is it shared?

The RS-485 port is on its own UART port.

## Can I mix the current sensors, so CT and Rogowski?

Yes, you can mix and match the sensors on the different inputs, if required.  

See this video.  Although it is for the IPEM SIX, the functionality, and settings, is the same.
https://www.youtube.com/watch?v=qVG5GQhBSsg&t=360s

## Does the IPEM S3-IA allow the capture of the raw ADC stream from ATM90E36A in DMA mode 

Yes.

## How does the AC Voltage inputs work?

The three AC voltage sense inputs are configured, depending on your installation requirement.

See this video.  Although it is for the IPEM SIX, the functionality, and settings, is the same. 
https://www.youtube.com/watch?v=qVG5GQhBSsg&t=267s

## Are there any ESP32-S3 raw DMA acquisition code available from ATM90E36A

Not that I am aware (yet), and also on the IPEM S3-AI as it is so new.

However, I know other IPEM E36 boards have been used for this.  

Also Professor Busvelle, Universite de Toulon, also used the IPEM E36 during an in-depth investigation.  Details can be found [here.](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Non%E2%80%90intrusive-load-monitoring-(NILM))

