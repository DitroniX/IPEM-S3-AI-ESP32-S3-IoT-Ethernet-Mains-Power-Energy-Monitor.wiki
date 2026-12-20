# OneWire connection and test

OneWire is a single-wire digital bus used by devices such as the DS18B20 temperature probe. Each probe uses one data conductor and a common ground; a pull-up resistor holds the data line high. Multiple probes may share the bus, each identified by its unique ROM code.

## IPEM S3-AI connection

On board revision 1.2611.104, the OneWire data signal is routed through the opto output:

- **OPTO_PWM net → ESP32-S3 GPIO39**
- Fit the OneWire links as shown in the connection graphics. The default jumper positions are highlighted in yellow in the baseline graphic.
- The three terminal connections are **+3V3 supply**, **OPTO_PWM / OneWire data**, and **GND / OPTO_GND**.
- The board provides **3V3 on the terminal block when the appropriate link is fitted**. Make this link before connecting the probe supply.
- Connect the DS18B20 with three wires: **VDD → +3V3**, **DQ → OPTO_PWM / GPIO39**, and **GND → GND**.
- Fit a pull-up resistor from **DQ/data to +3V3**. Use **1 kΩ**, or three **2.2 kΩ** resistors in parallel (approximately 733 Ω), as shown in the photographs.

The terminal-block pin order and jumper positions must match the board connection graphic. Remove the OPTO_GND link when using the isolated OneWire arrangement; do not exceed the optocoupler output limits.

### Connection and jumper graphics

![OneWire jumper baseline](IPEM-S3AI-OneWire-Jumper-Baseline.jpg)

![OneWire terminal connections](IPEM-S3AI-OneWire-Terminal-Connections.jpg)

The close-up below shows the three probe wires and the pull-up resistor connected between data and 3V3:

![OneWire jumper and pull-up close-up](IPEM-S3AI-OneWire-Jumpers-Closeup.jpg)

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
