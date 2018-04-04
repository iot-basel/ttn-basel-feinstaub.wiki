Unsere Anleitung bezieht sich auf den WeMos Lolin32 (ESP32 based board). Der Mikorocontroller ist das Herzstück der Installation und wird mit den folgenden peripheren Geräten verbunden:
* Feinstaubsensor SDS011
* Temperatur/Feuchtigkeit/Drucksensor BMP280
* LoRaWAN Modul RFM95

![Wiring Diagram](https://raw.githubusercontent.com/iot-basel/ttn-basel-feinstaub/e0f9617e8a64b271d46f6771c5f7e5fec5e4217e/wiki/Pinout.png)

### Anschluss SDS011
 * D16   ->    TX
 * D17   ->    RX
 * GND   ->    GND
 * 3V3   ->    3V3

### Anschluss BMP280
 *  D21   ->    SDA
 *  D22   ->    SCL
 * GND   ->    GND
 * 3V3   ->    3V3

### Anschluss RFM95
 * D13   ->    RST
 * D5    ->    nSS
 * D18   ->    SCK
 * D23   ->    MOSI
 * D19   ->    MISO
 * D12   ->    DIO0
 * D14   ->    DIO1
 * D27   ->    DIO2
 * GND   ->    GND
 * 3V3   ->    3V3

 