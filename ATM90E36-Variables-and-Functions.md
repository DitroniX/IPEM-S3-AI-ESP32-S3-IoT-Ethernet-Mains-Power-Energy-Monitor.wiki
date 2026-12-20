Below is an example list of the **IPEM S3-AI** variables, which are available from the ATM90E36 and the board devices.

## Basics

In basic terms, you have [Voltage (V)](https://ditronix.github.io/projects/ipem-plus/AC-Mains-Voltage-Sense-Input.html) and [Current (I)](https://ditronix.github.io/projects/ipem-plus/AC-Current-and-Power-Monitoring.html).  From these, you can easily derive [Power (W)](https://ditronix.github.io/projects/ipem-plus/AC-Current-and-Power-Monitoring.html#deriving-power), via the standard formula P = I x V.

The direction of AC current flow, determines if you are importing or exporting.

## Existing Library

An existing library of ATM90E36 functions will be taken from my [IPEM FLIX](https://github.com/DitroniX/FLIX-DitroniX-Power-Energy-Monitors-Firmware) and [EPEM FLEX](https://github.com/DitroniX/FLEX-DitroniX-Power-Energy-Monitor-Firmware) test firmware, and is being expanded  further, as listed below.

## Home Assistant

The existing IPEM/EPEM (ESPHome Components) [Home Assistant integrations](https://ditronix.github.io/projects/home-assistant/) are being updated.  This is another basic example [IPEM Example](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor/tree/main/Code/Home%20Assistant)

*Although the 'ESPHome Component' route works, any help would be appreciated to integrate this in the main HA Build.*

## Real-Time Variables and Values

The actual real-time values from the registers (test library functions in brackets), which you get from the **IPEM Plus**, include (*Provisional*):

* **Line Voltages (AC Mains RMS AC Voltage)**
	* LineVoltage1 (GetLineVoltage1)
	* LineVoltage2 (GetLineVoltage2)
	* LineVoltage3 (GetLineVoltage3)
	* *Calculated*
		* LineVoltageTotal (GetLineVoltageTotalAverage)
		* LineSplitVoltageTotal (GetLineSplitVoltageTotalAverage)		* 
* **Line Current (AC Mains RMS Current)**
	* LineCurrentCT1 (GetLineCurrent1)
	* LineCurrentCT2  (GetLineCurrent2)
	* LineCurrentCT3 (GetLineCurrent3)
	* LineCurrentCTN (GetLineCurrentN) 
 	* *Calculated*
		* LineCurrentTotal (GetLineCurrentTotalAverage)
		* LineSplitCurrentTotal (GetLineSplitCurrentTotalAverage)	
* **Calculated Power in Watts (Line Voltage * Line Current)**
 	* *Calculated* 
		* CalculatedPowerCT1 (GetCalculatedPower1)	
		* CalculatedPowerCT2 (GetCalculatedPower2)	
		* CalculatedPowerCT3 (GetCalculatedPower3)	
		* CalculatedPowerCTN (GetCalculatedPowerN)	
		* CalculatedTotalPower (GetCalculatedTotalPower)
* **Active Power (Absorbed or Used by the Load)**
	* ActivePowerCT1 (GetActivePower1)
	* ActivePowerCT2 (GetActivePower2)
	* ActivePowerCT3 (GetActivePower3)
	* TotalActivePower (GetTotalActivePower)
 	* *Calculated*  
		* CalculatedTotalActivePower (GetCalculatedTotalActivePower)
* **Active Power Import (Always a Positive Number of Active Power)**
	* ActivePowerImportCT1 (GetActiveImportPower1)
	* ActivePowerImportCT2 (GetActiveImportPower2)
	* ActivePowerImportCT3 (GetActiveImportPower3)
 	* *Calculated*   
		* TotalActivePowerImport (GetTotalActivePowerImport)
* **Active Power Export (Always a Positive Number of Active Power)**
	* ActivePowerExportCT1 (GetActiveExportPower1)
	* ActivePowerExportCT2 (GetActiveExportPower2)
	* ActivePowerExportCT3 (GetActiveExportPower3)
 	* *Calculated*   
		* TotalActivePowerExport (GetTotalActivePowerExport)
* **Reactive Power**
	* ReactivePowerCT1 (GetReactivePower1)
	* ReactivePowerCT2  (GetReactivePower2)
	* ReactivePowerCT3  (GetReactivePower3)
	* TotalReactivePower (GetTotalReactivePower)
 	* **Calculated*  
		* CalculatedTotalReactivePower (GetCalculatedTotalReactivePower)
* **Apparent Power  (Total Amount of Power Flowing from Source to Load)**
	* ApparentPowerCT1 (GetApparentPower1)
	* ApparentPowerCT2 (GetApparentPower2)
	* ApparentPowerCT3 (GetApparentPower3)
	* TotalApparentPower (GetTotalApparentPower)
 	* *Calculated*
		* CalculatedTotalApparentPower (GetCalculatedTotalApparentPower)
* **Power Factors**
	* PowerFactorCT1 (GetPowerFactor1)
	* PowerFactorCT2 (GetPowerFactor2)
	* PowerFactorCT3 (GetPowerFactor3)
	* TotalPowerFactor (GetTotalPowerFactor)
* **Harmonic Voltage**
	* VHarmCT1 (GetVHarm1)
	* VHarmCT2 (GetVHarm2)
	* VHarmCT3 (GetVHarm3)
* **Harmonic Current**
	* CHarmCT1 (GetCHarm1)
	* CHarmCT2 (GetCHarm2)
	* CHarmCT3 (GetCHarm3)
* **Phase Angles**
	* PhaseAngleCT1 (GetPhase1)
	* PhaseAngleCT2 (GetPhase2) 
	* PhaseAngleCT3 (GetPhase3)
* **Others**
	* TotalActiveFundPower
	* TotalActiveHarPower
	* ImportEnergy (GetImportEnergy)
	* ExportEnergy (GetExportEnergy)
* **Misc**
	* ChipTemperature(GetChipTemperature)
	* LineFrequency [Mains Frequency Hz] (GetLineFrequency)
	* TMP102 Temperature Sensor (GetBoardTemperature)
	* DCV [DC Input Voltage] (GetDCV)
* **System Status**
	* (GetSysStatus0)
	* (GetSysStatus1)
	* (GetMeterStatus0)
	* (GetMeterStatus1)
	* (CalibrationError)

E&OE
## Related board reference

[Board devices and functions](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) explains the fitted devices, their purpose, interfaces, and relevant firmware drivers.
