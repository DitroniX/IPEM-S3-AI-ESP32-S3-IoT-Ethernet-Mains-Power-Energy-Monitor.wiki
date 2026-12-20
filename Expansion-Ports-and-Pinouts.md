All the latest boards include two expansion ports.  These are based on JST 1mm SH connectors.

#### Interfaces

**- 6 Way which provides a SPI connection.** 
	- When used alongside the Display Board, this is used to add MicroSD card,

**- 12 Way which provides I2C, Power and GPIO**
	- When used alongside the Display Board, provides LED, USB and Push Button Interface,

#### Looms

The Display User Panels come with pin-to-pin connectors, so they can plug directly into the main board and user panel. Alternatively, you can use the open ended looms for your projects.

<img width="2000" alt="JST 6 and 12W Looms" src="https://github.com/user-attachments/assets/8bbfed00-9a5d-42e2-a953-2779bafd8b59" />

### Pin Connections

#### 6 Way (SPI, VCC)

 1. Ground
 2. CS_EXT
 3. SCLK
 4. MISO
 5. MOSI
 6. +3V3
 
<img width="2000" alt="Ribbon Cable 6W JST OPEN" src="https://github.com/user-attachments/assets/1174a9a8-4e46-46d7-9e32-b7822746ba76" />

#### 12 Way (I2C, GPIO, VCC)

 1. Ground
 2. +3V3
 3. +5V
 4. GP (check board schematic for GPIO)
 5. SCL
 6. SDA
 8. /PGM
 9. /RST (ESP)
 10. LED_RGB
 11. USB D-
 12. USB D+
 13. Ground
 
<img width="2000" alt="Ribbon Cable 12W Open" src="https://github.com/user-attachments/assets/1e3dd036-8a7f-4ed7-8f8a-83de4b6f2db8" />

#### USB

The USB when using the display user panels is directly connected to the USB socket D+/D-.   

On the main board, the USB is paralleled with the on-board USB socket.

The user panel USB can also power the board.


#### Display User Panel

Further information can be found [here](https://ditronix.github.io/projects/display-panels/Display-Board-Pin-Mapping.html )


## Related board reference

[Board devices and functions](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) explains the fitted devices, their purpose, interfaces, and relevant firmware drivers.
