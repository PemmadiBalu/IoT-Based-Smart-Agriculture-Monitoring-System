
🌱 IoT-Based Smart Agriculture Monitoring System

Smart Irrigation Using NodeMCU ESP8266, Soil Moisture Sensor & ThingSpeak

"IoT" (https://img.shields.io/badge/IoT-Smart%20Agriculture-green)
"ESP8266" (https://img.shields.io/badge/Board-NodeMCU%20ESP8266-blue)
"Language" (https://img.shields.io/badge/Language-C%2FC%2B%2B-orange)
"Cloud" (https://img.shields.io/badge/Cloud-ThingSpeak-purple)
"Status" (https://img.shields.io/badge/Project-Prototype-success)

📌 1. Project Overview

The IoT-Based Smart Agriculture Monitoring System is an intelligent agricultural project designed to monitor soil moisture, temperature, and humidity in real time.

This project uses a NodeMCU ESP8266 microcontroller connected to sensors to collect environmental data. The collected data is transmitted through Wi-Fi to the ThingSpeak cloud platform for real-time monitoring and visualization.

The system also provides automatic irrigation using a relay module and a mini water pump. When soil moisture falls below a predefined threshold, the water pump automatically turns ON. When sufficient moisture is detected, the pump turns OFF.

The main objective is to reduce water wastage, improve irrigation efficiency, and support smart farming.

🎯 2. Project Objectives

- Monitor soil moisture in real time.
- Measure temperature and humidity.
- Automate irrigation using a water pump.
- Upload sensor data to the cloud.
- Monitor agricultural conditions remotely.
- Reduce unnecessary water consumption.
- Develop a low-cost smart agriculture solution.

⭐ 3. Key Features

- Real-Time Soil Monitoring: Measures soil moisture percentage.
- Temperature Monitoring: Tracks surrounding air temperature.
- Humidity Monitoring: Measures environmental humidity.
- Automatic Irrigation: Controls the water pump based on soil moisture.
- Cloud Connectivity: Sends sensor data to ThingSpeak.
- Wi-Fi Communication: Uses ESP8266 wireless connectivity.
- Serial Monitoring: Displays sensor readings and debugging information.
- Optional OLED Display: Displays readings locally.

🛠️ 4. Hardware Requirements

No.| Component| Quantity
1| NodeMCU ESP8266 (ESP-12E)| 1
2| Capacitive Soil Moisture Sensor v1.2| 1
3| DHT11 or DHT22 Sensor| 1
4| 1-Channel 5V Relay Module| 1
5| 5V–12V Mini Submersible DC Water Pump| 1
6| External Power Supply| 1
7| Breadboard| 1
8| Jumper Wires| 1 Set
9| Micro-USB Data Cable| 1
10| 0.96-inch I2C OLED Display| Optional

💻 5. Software Requirements

Software / Technology| Purpose
Arduino IDE| Programming environment
Embedded C/C++| ESP8266 programming
ESP8266 Board Package| Microcontroller support
ThingSpeak| Cloud data monitoring
Wi-Fi| Wireless communication
DHT Library| Temperature and humidity readings
Serial Monitor| Debugging and testing

🔌 6. Circuit Connections

A. Soil Moisture Sensor

Sensor Pin| NodeMCU Pin
VCC| 3V3
GND| GND
AOUT| A0

B. DHT11 / DHT22 Sensor

Sensor Pin| NodeMCU Pin
VCC| 3V3
GND| GND
DATA| D4 (GPIO2)

For a bare DHT sensor, use a 10kΩ pull-up resistor between DATA and 3V3. Check your sensor module's requirements.

C. Relay Module

Relay Pin| NodeMCU Pin
VCC| VIN (5V)
GND| GND
IN| D5 (GPIO14)

D. Water Pump Connections

Component| Connection
External Supply (+)| Relay COM
Relay NO| Pump (+)
Pump (-)| External Supply (-)

Important Safety Instructions:

- Never connect the water pump directly to an ESP8266 GPIO pin.
- Use a separate power supply suitable for the pump.
- Check relay active-LOW or active-HIGH operation.
- Test the relay without connecting the pump first.
- Keep water away from the electronic circuit.
- Use appropriate electrical insulation and protection.

E. Optional OLED Display

OLED Pin| NodeMCU Pin
VCC| 3V3
GND| GND
SDA| D2 (GPIO4)
SCL| D1 (GPIO5)

⚙️ 7. System Architecture

The system follows this workflow:

       SOIL MOISTURE SENSOR
                |
                |
           DHT11 / DHT22
                |
                |
                v
       NODEMCU ESP8266
                |
         Sensor Processing
                |
         +------+------+
         |             |
         v             v
    Relay Module    Wi-Fi
         |             |
         v             v
     Water Pump    ThingSpeak
                       |
                       v
                 Cloud Dashboard
                       |
                       v
                Remote Monitoring

Working Process

1. Sensors collect soil moisture, temperature, and humidity readings.
2. NodeMCU ESP8266 processes the sensor data.
3. Soil moisture is converted into a percentage.
4. The system checks the configured moisture threshold.
5. If soil moisture is below 35%, the relay activates the water pump.
6. If soil moisture reaches the required level, the pump switches OFF.
7. Sensor readings are uploaded to ThingSpeak through Wi-Fi.
8. Users can monitor the readings using the cloud dashboard.

☁️ 8. ThingSpeak Cloud Configuration

ThingSpeak is used to collect, store, and visualize sensor readings.

Step 1: Create an Account

Visit:

https://thingspeak.com/

Create a free account or sign in.

Step 2: Create a Channel

1. Open ThingSpeak.

2. Select Channels.

3. Click New Channel.

4. Enter the channel name:
   
   Smart Agriculture Monitoring

Step 3: Configure Channel Fields

Enable the following three fields:

Field| Name| Unit
Field 1| Soil Moisture| %
Field 2| Temperature| °C
Field 3| Humidity| %

Step 4: Get API Key

1. Open your created channel.
2. Select the API Keys tab.
3. Copy the Write API Key.
4. Add the key to your Arduino program.

Keep your API key private.

📚 9. Arduino IDE Installation

Step 1: Install Arduino IDE

Download:

https://www.arduino.cc/en/software

Step 2: Install ESP8266 Board Package

Open Arduino IDE.

Go to:

File → Preferences → Additional Boards Manager URLs

Add the following URL:

http://arduino.esp8266.com/stable/package_esp8266com_index.json

Step 3: Install ESP8266

Go to:

Tools → Board → Boards Manager

Search for:

"esp8266"

Install:

ESP8266 by ESP8266 Community

Step 4: Select Board

Go to:

Tools → Board → ESP8266 Boards → NodeMCU 1.0 (ESP-12E Module)

Step 5: Install Required Libraries

Open:

Sketch → Include Library → Manage Libraries

Install:

1. DHT sensor library by Adafruit
2. Adafruit Unified Sensor by Adafruit

The ThingSpeak Arduino library is optional because the firmware uses ESP8266HTTPClient.

🔐 10. Project Configuration

Before uploading the Arduino program, configure your Wi-Fi and ThingSpeak credentials.

const char* WIFI_SSID = "YOUR_WIFI_NAME";

const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";

const char* THINGSPEAK_API_KEY = "YOUR_WRITE_API_KEY";

Configure the DHT sensor:

#define DHT_TYPE DHT11

If you are using DHT22, change it to:

#define DHT_TYPE DHT22

Soil Moisture Calibration

const int DRY_VALUE = 820;

const int WET_VALUE = 340;

These are initial example values. Calibrate them using your own sensor.

Irrigation Threshold

const int MOISTURE_THRESHOLD = 35;

The pump turns ON when moisture is below 35%.

Cloud Update Interval

const unsigned long UPDATE_INTERVAL_MS = 20000;

The system sends data every 20 seconds.

Keep the update interval at or above 15 seconds for the ThingSpeak free tier.

🚀 11. How to Run the Project

1. Download or clone the GitHub repository.
2. Open the firmware folder.
3. Open the ".ino" file in Arduino IDE.
4. Connect the NodeMCU ESP8266 using a USB cable.
5. Enter Wi-Fi credentials.
6. Enter the ThingSpeak Write API Key.
7. Configure DHT11 or DHT22.
8. Select the correct ESP8266 board and COM port.
9. Upload the Arduino program.
10. Open Serial Monitor at 115200 baud.
11. Verify sensor readings.
12. Check the ThingSpeak dashboard.

Note: Initially test the sensors and relay without connecting the pump. Connect the pump only after verifying the circuit and power supply.

🧪 12. Testing and Calibration

Test 1: Soil Moisture Sensor

- Keep the sensor in dry air and record the raw reading.
- Place the probe in damp soil and record the reading.
- Update DRY_VALUE and WET_VALUE.
- Verify the percentage changes correctly.

Keep the sensor's electronic components dry.

Test 2: Temperature and Humidity

Check the DHT11/DHT22 readings using the Serial Monitor.

Test 3: Relay Module

- Simulate dry soil conditions.
- Verify the relay activates.
- Simulate sufficient soil moisture.
- Verify the relay switches OFF.

Test 4: ThingSpeak Dashboard

Confirm that the following readings are updated:

- Field 1: Soil Moisture
- Field 2: Temperature
- Field 3: Humidity

Test 5: Automatic Irrigation

Connect the pump using the external power supply and relay.

Verify that:

- Dry soil → Pump ON.
- Moist soil → Pump OFF.

Supervise the pump during testing.

🐛 13. Troubleshooting

Problem| Possible Cause| Solution
DHT sensor not working| Incorrect wiring| Check D4 and sensor type
Soil moisture always 0%| Incorrect calibration| Update DRY_VALUE and WET_VALUE
Soil moisture always 100%| Incorrect calibration| Check raw sensor values
Relay working opposite| Relay logic mismatch| Change RELAY_ACTIVE_LOW
ESP8266 restarting| Pump power problem| Use a separate pump supply
ThingSpeak not updating| Invalid API key| Verify Write API Key
Wi-Fi not connecting| Incorrect credentials| Check SSID and password

📂 14. GitHub Project Structure

IoT-Based-Smart-Agriculture-Monitoring/
│
├── README.md
│
├── firmware/
│   └── smart_agriculture_esp8266.ino
│
├── hardware/
│   ├── circuit_diagram.png
│   └── components_list.md
│
├── docs/
│   └── project_guide.pdf
│
├── images/
│   ├── hardware_setup.jpg
│   ├── circuit_connections.png
│   └── thingspeak_dashboard.png
│
├── .gitignore
│
└── LICENSE

🔮 15. Future Enhancements

The following features can be added in future versions:

- Mobile application for remote monitoring.
- Python backend using Flask or FastAPI.
- Database integration using MySQL or SQLite.
- Real-time notifications for low soil moisture.
- Multiple soil moisture sensors for different agricultural zones.
- Manual water pump control through an application.
- OLED display for local monitoring.
- Advanced irrigation scheduling.
- Data analytics and historical reports.
- Integration with weather forecasting services.

These are proposed extensions and are not included in the current ESP8266 firmware.

🌍 16. Applications

- Smart farming
- Home gardening
- Greenhouse monitoring
- Agricultural research
- Automatic irrigation systems
- Small-scale farming
- Plant nursery monitoring

🎓 17. Learning Outcomes

Through this project, students can learn:

- Embedded C/C++ programming
- IoT fundamentals
- ESP8266 microcontroller programming
- Sensor interfacing
- Analog signal reading
- Relay-based automation
- Wi-Fi communication
- Cloud IoT integration
- ThingSpeak data visualization
- Hardware debugging and testing

👨‍💻 18. Author

Balu Pemmadi

B.Tech – Computer Science and Engineering
Specialization: Artificial Intelligence and Data Science

Technical Interests:

- Internet of Things (IoT)
- Industrial Automation
- Embedded Systems
- Python Programming
- Artificial Intelligence

GitHub: https://github.com/PemmadiBalu

LinkedIn: https://linkedin.com/in/balu-pemmadi

📄 19. Project Documentation

The complete project guide includes:

- Project overview
- Hardware components
- Circuit connections
- Arduino IDE setup
- ThingSpeak cloud configuration
- ESP8266 source code
- Testing and calibration
- Troubleshooting

Add the supplied project PDF to the "docs/" folder.

📜 20. License

This project can be published under the MIT License. Add a "LICENSE" file containing the MIT license text before publishing under that license.

---

⭐ If you find this project useful, consider giving the repository a star!

Project: IoT-Based Smart Agriculture Monitoring System
Platform: NodeMCU ESP8266
Programming Language: Embedded C/C++
Cloud Platform: ThingSpeak
Application: Smart Irrigation and Agriculture Monitoring

