The **IPEM S3-AI** has an on-board Power-Over-Ethernet (PoE), Switch mode power supply.

_PoE not enabled on the Pre-Production Version of the board._

## PoE board overview

Locate the Ethernet/PoE input and optional JP6 preload on the board. The detailed preload and status guides follow below.

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-PoE-Board-Overview.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-PoE-Board-Overview.png" alt="IPEM S3-AI PoE board overview and preload location" width="2000" /></a>

## Power Source

This on-board power supply allows the board to be completely powered from an external PoE 48V DC source.   The power source could be derived from:

 - Ethernet Switch, with built-in PoE
 - PoE Injector, or Dedicated PoE PSU

## Isolation

The **IPEM S3-AI** PoE is isolated, which means the external PoE (Power-Over-Ethernet), supply which is connected to the Ethernet port, is completely isolated from the **IPEM S3-AI** boards 3V3 and ground.

The board PoE is completely isolated from ground and any protective earth, through an on-board transformer.

## PoE Ethernet Pin Connections

The **IPEM S3-AI** PoE is designed to use the following standard wire pairs:

- Pin 1/2 and Pin 3/6
or
- Pin 4/5 and Pin 7/8

## Safety

PoE (Power-Over-Ethernet), voltage is specified at 48V to avoid electrical shock to the user.  This is because a dry human skin begins to break down and conduct at about 50V DC.  PoE is considered safe.

Wet or sweaty skin dissolves natural body salts into ions.  This may drastically lower surface skin resistance and making lower voltages far more noticeable and potentially dangerous

*Note: The PoE voltage falls below Safety Extra-Low Voltage (SELV) limits, which is 120 V DC under normal and single-fault conditions.  The terms SELV is not recognized in the IEC 62368-1 standard (which replaced the replaced the legacy standards like IEC 60950-1), but for reference.*

This operating voltage is below the [Low Voltage Directive 2014/35/EU](https://single-market-economy.ec.europa.eu/sectors/electrical-and-electronic-engineering-industries-eei/low-voltage-directive-lvd_en) of 75V DC.

## Voltage Range
The PoE (Power-Over-Ethernet), Voltage is 48V DC nominal.  However it has the below operating range:

-   IEEE 802.3af (PoE)
	-	44–57V DC typically 48V.  This delivering up to 15.4W of power
-   IEEE 802.3at (PoE+)
	- 50–57V DC.  This delivering up to 30W of power

## Ethernet Cable Distance

The standard maximum distance for PoE (Power-Over-Ethernet),  is 100 meters (328 feet), between the power source (network switch or PoE Injector) and the end device. 

Running a single Ethernet cable beyond this 100-meter limit typically causes voltage drops (power loss) and signal degradation.  

### Voltage Drop and Cable Type 

The voltage can also degrade depending on the quality of the Ethernet cable and strand size.

A quality Power over Ethernet (PoE) cable requires 100% pure bare copper wire and a proper core thickness to prevent overheating and voltage loss.  

Ideal Cat6 cable, or conductors using (22 AWG) than Cat5e.   The lower the AWG number means a thicker copper core.

Avoid cable using 26 AWG or higher, and also cheap CCA (Copper Clad Aluminium), or CCS (Copper Clad Steel) alternatives for long runs.

For outdoor runs, select a UV-resistant and waterproof cable, or direct-burial jackets, with solid copper wiring.



## Power path diagram

The [Board devices and interfaces diagram](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Interfaces-Diagram) shows the S3 PoE input, Si3402-B and isolated converter, 12 V output, and the main 3.3 V regulator. A printable A3 PDF is provided on that page.

## Related board reference

[Board devices and functions](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) explains the fitted devices, their purpose, interfaces, and relevant firmware drivers.


## JP6 preload jumper and status checks

### Locate JP6 on the board

The highlighted JP6 two-pin header is beside the User/PGM button, near the PrePoE marking. It is the optional PoE preload link.
<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-PoE-Preload-Jumper-Location.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-PoE-Preload-Jumper-Location.png" alt="JP6 PoE preload jumper location on the S3 board" width="2000" /></a>

- Normally leave JP6 open when PoE remains stable.
- If the PoE supply disconnects under a very light load, disconnect power, fit one jumper across JP6, then test the actual switch or injector.
- The preload adds continuous power consumption and is not a universal fix for every dropout.

### Preload function and voltage indicators

The companion graphic below explains the preload choices and the separate HV input and PoE 12V output indicators.



<a href="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-PoE-Preload-and-Status.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-PoE-Preload-and-Status.png" alt="IPEM S3-AI PoE Preload and Status" width="2000" /></a>



## Related illustrated guides

- [DC and AC Board Power](https://docs.ditronix.net/projects/ipem-s3-ai/AC-or-DC-Powering)
