![Wiring Diagram](https://raw.githubusercontent.com/iot-basel/ttn-basel-feinstaub/e0f9617e8a64b271d46f6771c5f7e5fec5e4217e/wiki/Pinout.png)

* * * *  D O I T  * * *                  Board: ESP32 Dev Module
 * ESP32  ---->  HOPR-RFM95 modul
 *  D5    ->    nSS
 *  D18   ->    SCK
 *  D19   ->    MISO
 *  D23   ->    MOSI
 *  D13   ->    RST
 *  D12   ->    DIO0
 *  D14   ->    DIO1
 *   
 *        --->  BMP280   (+3V3, GND)
 *  D21   ->    SDA
 *  D22   ->    SCL
 *  
 *        --->  DHT22    (+3V3, GND)
 *  D27   ->    Data    
 *      
 *            --->  SDS011   (+5, GND)
 *  D6  Rx2   ->    Tx
 *  D7  Tx2   ->    Rx    
 * 
---------------------------------
 * * * *  W E M O S  * * *                Board: "WEMOS" WiFi&Bluetooth Battery
 * ESP32      --->  HOPR-RFM95 modul
 *  GND       ->    Top Right
 *  3V3       ->    Bottom Right
 *  SS/5/LED  ->    nSS
 *  SCK/18    ->    SCK
 *  MISO/19   ->    MISO
 *  MOSI/23   ->    MOSI
 *  A4/32     ->    RST
 *  A15/12    ->    DIO0
 *  A16/14    ->    DIO1
 *   
 *           --->  BMP280  (+3V3, GND)
 *  SDA/21   ->    SDA
 *  SCL/22   ->    SCL
 *  
 *           --->  DHT22   (+3V3, GND)
 *  A17/27   ->    Data    
 *      
 *           --->  SDS011  (+5, GND)
 *  16       ->    Tx
 *  17       ->    Rx    
 * 
 * 
 * 