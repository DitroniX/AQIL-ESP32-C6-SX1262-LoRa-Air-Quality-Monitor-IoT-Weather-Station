# AQIL - ESP32-C6 SX1262 LoRa Air Quality Monitor IoT Weather Station

<!-- ditronix-project-overview -->
AQIL combines ESP32-C6 and LoRa with air-quality and environmental sensors for remote monitoring and weather-station projects.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/aqil/) · [Code docs](https://docs.ditronix.net/code/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/) · [Board devices](https://docs.ditronix.net/projects/aqil/Board-Devices-and-Functions) · [Board updates](https://docs.ditronix.net/projects/aqil/Updates) · [Discussions](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Processor and radio | ESP32-C6 with an SX1262 LoRa interface. |
| Air quality | CO₂ sensing using the documented fitted sensor variant. |
| Environment | BME280 temperature, humidity and barometric-pressure measurements. |
| Additional sensing | Ambient light sensing and external sensor interfaces. |
| Expansion | I²C display and peripheral connections. |
<!-- /ditronix-project-at-a-glance -->

**Supporting STEM Electronic Internet of Things & Home Automation Technology for Smart Energy Monitoring**




**AQIL** is an ESP32-C6 (2.4GHz), based SX1262 LoRa Air Quality Monitor IoT Weather Station

STEM Educational | Home Automation | Hackster | LoRa Integration | Industrial Automation | Farming and Agriculture | Hydroponic Systems | Eco Farming

![AQIL Features](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/blob/main/Datasheets%20and%20Information/AQIL%20-%20ESP32-C6%20SX1262%20LoRa%20Air%20Quality%20Monitor%20IoT%20Weather%20Station.png)

![AQIL Board](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/blob/main/Datasheets%20and%20Information/AQIL%20ESP32-C6%20SX1262%20LoRa%20Air%20Quality%20Monitor%20IoT%20Weather%20Station%20Board.png)


**NEW SDK BOARD** - Now in Stock.

## History

The Compact Weather IoT Monitor boards such as the [CWX](https://github.com/DitroniX/CWX-Compact-Weather-Station) series, and [AQIX](https://github.com/DitroniX/AQIX-Air-Quality-Monitor-IoT-Weather-Station), have been popular, especially for education purposes  and home use.

Taking the CWX and AQIX concept, a new LoRa enabled version has been designed.  This is called AQIL.

## Features

High Precision Digital Environmental Monitor Sensors.

The **AQIL** board offers the following main features:

-   **Espressif ESP32-C6**
    -   WiFi, Bluetooth, Zigbee and Thread
-   **EByte E22-900MM22S**
    -   LoRa (LoRaWAN), SX1262 module for 850 MHz through to 930 MHz
-   **Sensirion SCD40 or SCD41**
    -   High Accuracy CO2 Sensor
    -   [SCD40](https://sensirion.com/products/catalog/SCD40)  – 400 to 2000 ppm, Accuracy ±50.0 ppm ±5.0 %m.v (Home)
    -   [SCD41](https://sensirion.com/products/catalog/SCD41)  – 400 to 5000 ppm, Accuracy ±50.0 ppm ±2.5 %m.v (Home, Office, Industry)
-   **Bosch BME280**
    -   High Precision Barometric Pressure, Relative Humidity and Temperature
    -   **Barometric Pressure** 300…1100 hPa (millibar)
        – Accuracy ±0.25%
        – which is equivalent to 1m at 400m height change
        – RMS Noise 0.2 Pa
        – which is equivalent to 1.7 cm
        – **Temperature** -40 to 85°C
        – Temperature coefficient offset ±1.5Pa/K.
        – which is equivalent to ±12.6cm at 1 °C temperature change
        – **Humidity**
        – 0 to 100 %
        – Accuracy tolerance ±3% relative humidity
        – Hysteresis ≤2% relative humidity
-   **Ambient Light Sensor**
    -   SFH2440, providing spectral sensitivity adapted to human eye sensitivity
    -   Std. Light A; T = 2856 K Minimum 7 nA/lx
    -   Spectral range of sensitivity λ10% typically 400 to 690 nm
    -   Wavelength of max sensitivity λS max typically 620 nm
    -   ESP32-C6 ADC provides light voltage reading
-   **EEPROM P24C64C**
    -   64Kbit storage
    -   AT24C64 64Kbit
    -   On-board Data Logging
    -   On-board Parameters
    -   Firmware setup user parameters and configuration
-   **USB C**
    -   With UART for easy programming and development
    -   Board powering during development or use.
    -   Type C USB Connector
    -   CH340K USB UART 2Mbps Transceiver
    -   Easy programming. Select ‘ESP32C3 Dev Module’
    -   BAUD rate up to 921600 to speed up Flashing
    -   Serial Monitoring Debug and Remote Logging
    -   Power Can Be Taken from USB 5V (when Flashing).
-   **FET Output**
    -   External Relay or Sounder.
    -   GPIO or PWM
-   **OneWire (Dallas) Interface**
    -   External Sensors such as Soil Temperature Probe (DS18S20)
    -   Dallas OneWire Interface for External Temperatures
-   **I2C Interface Display**
    -   OLED Display
    -   PCB 4 Pin Header Connector
-   **I2C Interface Sensors**
    -   External Sensors such as Soil Monitoring
    -   PCB 4 Pin Header Connector
-   **Buttons**
    -   Reset
    -   User (Program or GP9 Detect)
-   **Battery Voltage Monitor**
    -   ESP32-C6 ADC provides battery voltage reading
-   **3V3 LDO**
    -   AMS1117 LDO allowing use of external DC input 4.5V to 15V
-   **LED**
    -   RGB, Ext DC LED
-   **Compact Design and Easy to Use**
    -   Board Size63 x 51mm
    -   4 x M3 mounting holes
    -   Operating Ambient Temperature -10 to +60 °
    -   Optional Conformal Coating – on request.
    -   Designed to fit into a Waterproof Clear Cover Enclosure

Power can be via external 5 to 15V DC, or using a CR123A 3V Lithium battery. CR123A Battery is not a rechargeable.

This board could also be powered from a Solar Panel.

## **Purchase**

Check the DitroniX website for AQIL boards, kit options and compatible accessories. Check the eBay store for current listings.

<p align="center"><a href="https://ditronix.net/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/DitroniX%20Shop.png" alt="DitroniX Shop" width="49%"></a> <a href="https://www.ebay.co.uk/usr/ditronixuk"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/eBay%20Shop.png" alt="DitroniX eBay Store" width="49%"></a></p>

## Updates

-   26-03-23 - Boards in stock for purchase.  Initially the SCD41 400 to 5000 ppm, high accuracy variant.
-   26-03-12 - Preproduction boards test complete.  Production being scheduled this month.
-   26-03-02 - Preproduction boards in test.
-   26-02-20 - In Beta Development
-   26-02-01 - Project Launched

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](Code/) for firmware and sketches | [Discussions](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/discussions) for questions and feedback |
| [Datasheets and information](Datasheets%20and%20Information/) for hardware documentation | [Issues](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/issues) for bug reports and fixes |
| [Certification](Certification/) for project and component records | [Contact DitroniX](https://ditronix.net/contact/) |
| [Project wiki](https://ditronix.github.io/projects/aqil/) for setup and technical guidance | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>

<!-- codex-root-tree -->
## Firmware and code tree

```text
Code/
├── Arduino/
```

See `Code/` for the complete firmware and example sources.
<!-- /codex-root-tree -->
