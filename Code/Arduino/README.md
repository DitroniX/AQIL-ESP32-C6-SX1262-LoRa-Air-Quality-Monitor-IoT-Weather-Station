## Getting started

Open an example from this folder, read its local README and source configuration, select the matching board and port, install the required libraries, and upload using the documented serial settings.

# AQIL Arduino examples

Arduino sketches for this repository.

## Example index

**Arduino IDE board** · Select **ESP32C6 Dev Module** under **Tools → Board → ESP32 Arduino**. Open the example sketch and select the connected port.

### Metering and calibration

| Example or folder | What it provides |
| --- | --- |
| [Battery Test](Battery_Test/) | Check battery-related readings on the test board. |

### Inputs, outputs and I²C peripherals

| Example or folder | What it provides |
| --- | --- |
| [BME280 Test](BME280_Test/) | Read the BME280 environmental sensor. |
| [Combined Sensor Test](Combined_Sensor_Test/) | Read multiple onboard sensors in one bench test. |
| [DOW Test](DOW_Test/) | Exercise the 1-Wire sensor interface. |
| [I2C Port Scanner Test](I2C_Port_Scanner_Test/) | List addresses that acknowledge on the I²C bus. |
| [Light Sensor Test](Light_Sensor_Test/) | Check readings from the ambient-light sensor. |
| [RGB LED Test](RGB_LED_Test/) | Exercise the addressable RGB LED output. |
| [SCD4x Sensor Test](SCD4x_Sensor_Test/) | Check readings from the SCD4x CO₂ sensor. |
| [User Button Test](User_Button_Test/) | Observe the user-button input and its reported state. |

### Communications

| Example or folder | What it provides |
| --- | --- |
| [LoRa Module Carrier Test](LoRa_Module_Carrier_Test/) | Generate an RF carrier for bench testing at the configured frequency. |
| [LoRa Module Channel Activity Detection Blocking Test](LoRa_Module_Channel_Activity_Detection_Blocking_Test/) | Exercise radio channel activity detection before sending. |
| [LoRa Module Morse Test](LoRa_Module_Morse_Test/) | Transmit a Morse-code test signal. |
| [LoRa Module RTTY Test](LoRa_Module_RTTY_Test/) | Exercise radioteletype transmission with the radio module. |
| [LoRa Module Spectrum Scan Test](LoRa_Module_Spectrum_Scan_Test/) | Use the SX1262 spectrum-scanning example to inspect radio activity. |
| [LoRa Module Test RadioLib](LoRa_Module_Test_RadioLib/) | Exercise basic radio setup and verify the module responds. |
| [LoRa Module TX Packet Test](LoRa_Module_TX_Packet_Test/) | Transmit a LoRa test packet and verify it on a compatible receiver. |
| [LoRa Point to Point Test](LoRa_Point_to_Point_Test/) | Test a direct LoRa link between compatible radios. |

[All code examples](../)

[Project README](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station#readme)

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/tree/main/Code) for firmware and sketches | [Discussions](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/discussions) for questions and feedback |
| [Datasheets and information](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/tree/main/Datasheets%20and%20Information) for hardware documentation | [Issues](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/issues) for bug reports and fixes |
| [Certification](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/tree/main/Certification) for project and component records | [Contact DitroniX](https://ditronix.net/pages/contact) |
| [Project documentation](https://ditronix.github.io/projects/aqil/) · [Product brochure](https://ditronix.github.io/projects/aqil/brochure/) | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>

## Reference documents

- [Board devices and functions](https://github.com/DitroniX/AQIL-ESP32-C6-SX1262-LoRa-Air-Quality-Monitor-IoT-Weather-Station/wiki/Board-Devices-and-Functions)
