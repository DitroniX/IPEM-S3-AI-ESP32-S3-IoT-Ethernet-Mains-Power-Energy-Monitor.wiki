# Welcome to the **IPEM S3~Ai** FAQ

![IPEM S3-AI](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20S3-A3%20PreProduction%20Top.jpg)  

## What Voltage range can the board can be powered from?

IPEM S3~Ai can be powered from a voltage range, 5V through to 20V, with an absolute maximum voltage of 32V DC, or RMS AC.

## Are all current inputs to the ATM90E36A available.

Yes, all FOUR current inputs are available from the terminal blocks.  So I1, I2, I3 (for the 1, 2 or 3 phases), and I4 (which is neutral on three phase).

## Can I monitor Neutral

All the IPEM ATM90E36A boards include the Neutral monitoring.  This IPEM S3AI is included.

You can thus monitor full 3 phase, with Neutral, or Split (2) phase, with Neutral.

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

Also Professor Busvelle, Universite de Toulon, also used the IPEM E36 during an in-depth investigation.  Details can be found [here.](https://ditronix.github.io/projects/ipem-s3-ai/Non-intrusive-load-monitoring-(NILM).html)

## Can the board switch between normal ATM90E36A register mode (RMS, P/Q/S, PF, harmonics, etc.) and raw ADC DMA mode in software without hardware modification?

Yes, you can using the ATM DMA Pin 36, and connected ESP32_S3 GPIO 42.

## Are both standard CTs such as SCT-013-100 100A/50mA and Rogowski coils supported on the current S3-AI hardware? 

Yes, they both are, selectable inputs via jumpers, for each channel.

See this video.  Although it is for the IPEM SIX, the functionality, and settings, is the same.
https://www.youtube.com/watch?v=qVG5GQhBSsg&t=360s

## Do I have to use the SCT-013-100 100A/50mA?

Absolutely not. This CT is simply the CT I use a as a baseline and for testing.   

You could use other CT, of different makes and current ranges.   

The ATM90E36A Registers IgainA, IgainB, IgainC and IgainN, would be adjusted to suit the CTs in use.

For register details see the [Wiki Register](https://ditronix.github.io/projects/ipem-s3-ai/ATM90E36-Variables-and-Functions.html) Page

## Can I have different CT's on the inputs

You could, although the ideal is to use the same brand and type.

The ATM90E36A Registers IgainA, IgainB, IgainC and IgainN, would be adjusted to suit the CTs in use.

For register details see the [Wiki Register](https://ditronix.github.io/projects/ipem-s3-ai/ATM90E36-Variables-and-Functions.html) Page

## Is the ATM Warning Out connected to a GPIO?

Yes, ATM WO pin 29, is connected to the ESP32-S3 GPIO 46.  With a pull down.

## What is the maximum current of the OPTO output?

The OPTO is a PC817C and has a absolute maximum collector current (Ic), of 50mA

## Can I use the ADC input as a means of control?

Absolutely, the ADS1115 can be used as a 'binary' input, or a voltage input.  

Just read the ADC input an apply your firmware logic as needed.

## What is the ADC voltage input range?

The ADC input is controllable.  0 to 3V3, or 0 to 75V maximum.

## Can the ADC monitor AC and DC?

Yes, and no.  Providing the AC negative is ABOVE ground then it will be OK.

## What is the PoE voltage range?

Whilst the nominal voltage is 48V DC, the Voltage range of the PoE is typically 37V to 57V.   The dropout voltage is around 32V.

## Is the Ethernet and ATM device on different SPI ports?

Yes they are of different SPI ports, and so run independently.  This is also important for ESPHome users.

## Do I need a battery on the DS3231SN RTC?

No, this is optional.  It enables the RTC to maintain time and date, upon power fail.

## Can I monitor the RTC /INT on the ESP32-S3?

Yes the DS3231SN /INT, pin 3, is connected to the ESP32-S3 GPIO 41

[DitroniX Home Assistant and ESPHome documentation](https://ditronix.github.io/projects/home-assistant/)


## Related illustrated guides

- [Power Mode Troubleshooting](https://docs.ditronix.net/projects/ipem-s3-ai/Power-Mode-Error---Not-Correct-Data-from-ATM90E36A)
