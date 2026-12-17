# OneWire connection and test

OneWire is a single-wire digital bus used by devices such as the DS18B20 temperature probe. Each probe uses one data conductor and a common ground; a pull-up resistor holds the data line high. Multiple probes may share the bus, each identified by its unique ROM code.

## IPEM S3-AI connection

On board revision 1.2611.104, the OneWire data signal is routed through the opto output:

- **OPTO_PWM net → ESP32-S3 GPIO39**
- Fit the OneWire links as shown in the connection graphic.
- Connect the probe supply to **+3V3**, data to **OPTO_PWM / GPIO39**, and ground to **OPTO_GND / GND** as applicable to the fitted isolation arrangement.

The terminal-block pin order and jumper positions must match the board connection graphic. Remove the OPTO_GND link when using the isolated OneWire arrangement; do not exceed the optocoupler output limits.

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
