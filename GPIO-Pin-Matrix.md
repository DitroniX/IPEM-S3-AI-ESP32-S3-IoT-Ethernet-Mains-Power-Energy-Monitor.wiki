## IPEM S3 AI - GPIO Pin Matrix

![IPEM S3AI Pin Matrix - GPIO Order](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/EPEM%20S3%20AI%20Pin%20Matrix%20-%20GPIO%20Order.png)

![IPEM S3AI Pin Matrix - Pin Order](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/EPEM%20S3%20AI%20Pin%20Matrix%20-%20Pin%20Order.png)

## SPI ATM (ATM90E36A, MicroSD, Expansion Port)

* ATM_MOSI GP6
* ATM_MISO GP5
* ATM_SCLK GP7

### Other Related for ATM90E36A

* /ATM_CS GP4
* /ATM_RST GP16
* ATM_IRQ0 GP38
* ATM_IRQ1 GP1
* ATM_DMA GP42
* ATM_WO GP40 (On Pre-Prod version GP46)

## SPI ETH (Ethernet)

* ETH_MOSI GP11
* ETH_MISO GP13
* ETH_SCLK GP12

### Other Related

* /ETH_CS GP10
* /ETH_RST GP15
* /ETH_INT GP14

## I2C

* SDA GP8
* SCL GP9

## RS485

* RS485_RXD GP18
* RS485_TXD GP17
* RS485_EN GP45

## USB (Type C UART)

* USB_RXD GP44
* USB_TXD GP43

## GPIO

* External GPI2
* GP46

## LEDs

* LED_RGB GP48
* LED RED GP2

## Expansion SPI (On SPI ATM)

* /EXT_CS GP3

## MicroSD SPI (On SPI ATM)

* /SD_CS GP21

## DS3231SN

* /DS_INT

## ADS1115 

* /ADC_ALRT GP47

## JTAG Header

Removed in production version.  Only on Pre-Prod version.

## Complete functional GPIO mapping comparison Pre-Prod and Production

| ESP32 GPIO | Pre-Production (No PoE .102) function/net | Production (.103 Onwards) function/net |
|---:|---|---|
| 0 | PGM | PGM |
| 1 | ATM_IRQ1 | ATM_IRQ1 |
| 2 | GPIO2 | GPIO2 |
| 3 | EXT_CS | EXT_CS |
| 4 | ATM_CS | ATM_CS |
| 5 | ATM_MISO | ATM_MISO |
| 6 | ATM_MOSI | ATM_MOSI |
| 7 | ATM_SCLK | ATM_SCLK |
| 8 | SDA | SDA |
| 9 | SCL | SCL |
| 10 | ETH_CS | ETH_CS |
| 11 | ETH_MOSI | ETH_MOSI |
| 12 | ETH_SCLK | ETH_SCLK |
| 13 | ETH_MISO | ETH_MISO |
| 14 | ETH_INT | ETH_INT |
| 15 | ETH_RST | ETH_RST |
| 16 | ATM_RST | ATM_RST |
| 17 | RS485_TXD | RS485_TXD |
| 18 | RS485_RXD | RS485_RXD |
| 19 | USBN | USBN |
| 20 | USBP | USBP |
| 21 | /SD_CS | /SD_CS |
| 35–37 | Module symbol marks unavailable/NC | Same |
| 38 | ATM_IRQ0 | ATM_IRQ0 |
| 39 | OPTO_PWM-TCK | OPTO_PWM |
| **40** | **TDO** | **ATM_WO** |
| 41 | DS_INT-TDI | DS_INT |
| 42 | ATM_DMA-TMS | ATM_DMA |
| 43 | USB_TXD / UART0 TX | Same |
| 44 | USB_RXD / UART0 RX | Same |
| 45 | RS485_EN | RS485_EN |
| **46** | **ATM_WO** | **GP46** |
| 47 | ADC_ALRT | ADC_ALRT |
| 48 | LED_RGB | LED_RGB |

## Related board reference

[Board devices and functions](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) explains the fitted devices, their purpose, interfaces, and relevant firmware drivers.
