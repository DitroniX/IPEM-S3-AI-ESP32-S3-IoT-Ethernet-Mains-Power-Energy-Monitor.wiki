# OneWire connection and test

OneWire is a single-wire digital bus used by devices such as the DS18B20 temperature probe. Each probe uses one data conductor and a common ground; a pull-up resistor holds the data line high. Multiple probes may share the bus, each identified by its unique ROM code.

## IPEM S3-AI connection

On board revision 1.2611.104, the OneWire data signal is routed through the opto output:

- **OPTO_PWM net → ESP32-S3 GPIO39**
- Fit the OneWire links as shown in the connection graphics. The default jumper positions are highlighted in yellow in the baseline graphic.
- The three terminal connections are **+3V3 supply**, **OPTO_PWM / OneWire data**, and **GND / OPTO_GND**.
- The board provides **3V3 on the terminal block when the appropriate link is fitted**. Make this link before connecting the probe supply.
- Connect the DS18B20 with three wires: **VDD → +3V3**, **DQ → OPTO_PWM / GPIO39**, and **GND → GND**.
- Fit one common pull-up resistor from **DQ/data to +3V3**. The wiring examples show **2K2 (2.2 kΩ)**; the required value depends on the device and cable length.

Fit **JP2 and JP3 at pins 1-2**, and leave **JP35 (OPTO_GND) not fitted**, as marked in the jumper overview. Connect probe ground to board ground. This powered OneWire arrangement is not a galvanically isolated sensor bus. Disconnect all board power before changing links or wiring.

### Connection and jumper graphics

[![OneWire jumper positions, JP35 not fitted, and terminal wiring keys](https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-OneWire-Baseline.png)](https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-OneWire-Baseline.png)

### Single-probe wiring

[![DS18B20 three-wire connection with one 2K2 pull-up](https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-OneWire-Probe-Wiring.png)](https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-OneWire-Probe-Wiring.png)

### Three probes on one bus

[![Three DS18B20 probes sharing power, ground and GPIO39 data with one common pull-up](https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-OneWire-Three-Probes.png)](https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-OneWire-Three-Probes.png)

All three probes connect in parallel to the same data signal, 3V3 and ground. Each probe has a unique ROM address, which firmware can use to identify it. The diagram shows **one shared pull-up**, not one per probe. Wire crossings without junction dots are not connected. These are signal diagrams; check the probe datasheet for its package pin order and cable identification.

### Connection photographs

![OneWire terminal connections](https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Diagrams/IPEM-S3AI-OneWire-Terminal-Connections.jpg)

The close-up below shows the three probe wires and a pull-up resistor connected between data and 3V3. The photographs illustrate an earlier resistor choice; use the wiring diagrams above for the current 2K2 example and device/cable-length note:

![OneWire jumper and pull-up close-up](https://raw.githubusercontent.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/main/Documents/Jumpers/IPEM-S3AI-OneWire-Jumpers-Closeup.jpg)

## Firmware example

```cpp
#include <OneWire.h>
#include <DallasTemperature.h>

constexpr uint8_t ONE_WIRE_PIN = 39; // OPTO_PWM
OneWire oneWire(ONE_WIRE_PIN);
DallasTemperature sensors(&oneWire);

void setup() {
  Serial.begin(115200);
  sensors.begin();
}

void loop() {
  sensors.requestTemperatures();
  Serial.printf("Probe %.2f C\\n", sensors.getTempCByIndex(0));
  delay(1000);
}
```

The bring-up firmware validates the DS18B20 ROM and scratchpad CRC before reporting the temperature.

For a complete Arduino example, see the [OneWire example in the Arduino code folder](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/tree/main/Code/Arduino).

## Related board reference

[Board devices and functions](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) explains the fitted devices, their purpose, interfaces, and relevant firmware drivers.


## Related illustrated guides

- [OPTO and PWM Options](https://docs.ditronix.net/projects/ipem-s3-ai/OPTO-and-PWM-Output)
