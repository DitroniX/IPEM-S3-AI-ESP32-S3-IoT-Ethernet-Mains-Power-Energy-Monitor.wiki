The **IPEM S3-AI** is able to be powered from either AC or DC.

## Power Options

 - DC supply can be from either:
	 - USB (5V VBUS)
	 - DC input via the Terminal Block (5-20V)

 - AC supply can be from the AC V1 Terminal Block, to Ground.
	 - 9 to 19V AC RMS

All three could equally be connected at the same time.  The higher voltage of the 3, will drive the SMPS Power Supply.

## Protection

All supplies are individually Schottky Diode Protected.

## Jumpers

Fitting the ‘AC to DC’ Jumper allows the IPEM Plus to be powered from either:
AC V1, DC or USB.

**NOTE**: If two, split or three phase AC inputs are used.  Then leave the V1-V2 and V2-V3 jumpers OFF!  AC power will be taken from V1 only.

Further information and discussion can also be found in the [AC Powering of IPEM Boards](https://github.com/DitroniX/DitroniX/discussions/8) 


## Configuration graphics

<a href="https://raw.githubusercontent.com/wiki/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/IPEM-S3AI-DC-and-AC-Board-Power.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/wiki/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/IPEM-S3AI-DC-and-AC-Board-Power.png" alt="IPEM S3-AI DC and AC Board Power" width="2000" /></a>

<a href="https://raw.githubusercontent.com/wiki/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/IPEM-S3AI-PoE-Preload-and-Status.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/wiki/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/IPEM-S3AI-PoE-Preload-and-Status.png" alt="IPEM S3-AI PoE Preload and Status" width="2000" /></a>
