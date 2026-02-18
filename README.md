# Plant Sensor System

An ESP32-based plant monitoring and care system that monitors soil moisture and controls a grow light. The system features a web dashboard for real-time monitoring and control via MQTT.

## Features

- **Real-time Soil Moisture Monitoring**: Capacitive moisture sensor provides accurate soil moisture readings (0-100%)
- **Smart Grow Light Control**: PWM-controlled grow light with adjustable brightness
- **Scheduled Lighting**: Configurable time-based schedule for automatic grow light operation
- **Web Dashboard**: Modern, responsive web interface for monitoring and control
- **MQTT Integration**: Real-time communication using MQTT protocol
- **WiFi Configuration**: Easy WiFi setup via captive portal (WiFiManager)
- **Multi-Device Support**: Monitor and control multiple plant sensors from a single dashboard
- **Time Synchronization**: NTP-based time sync for accurate scheduling (US Eastern timezone)
- **Manual Override**: Temporarily override scheduled settings

## Hardware Requirements

### ESP32 Setup
- ESP32 development board (e.g., ESP32 DevKit V1)
- Capacitive soil moisture sensor (connected to GPIO 34)
- Grow light with PWM control (connected to GPIO 18)
- 5V power supply

### MQTT Broker
- Raspberry Pi or any device running an MQTT broker (e.g., Mosquitto)
- Must be accessible at `raspberrypi.local` on port 1883
- WebSocket support on port 9001 for web dashboard

## Software Components

The project consists of three main components:

1. **ESP32 Firmware** (`esp_code/`): PlatformIO-based Arduino firmware for the ESP32
2. **Web Dashboard** (`esp_web/`): HTML/JavaScript web interface for monitoring and control
3. **Python MQTT Client** (`esp_web/plant_sensor_back.py`): Simple Python script for testing MQTT messages

## Installation & Setup

### 1. ESP32 Firmware

#### Prerequisites
- [PlatformIO](https://platformio.org/) installed (VS Code extension or CLI)

#### Build and Upload
```bash
cd esp_code
pio run --target upload
```

#### First-Time WiFi Setup
1. Power on the ESP32
2. Connect to the WiFi network named `plant-sensor-XXXX` (password: `plants123`)
3. Configure your WiFi credentials through the captive portal
4. The device will connect to your WiFi and start operating

#### MQTT Configuration
The firmware expects an MQTT broker at `raspberrypi.local:1883`. Update the following line in `main.cpp` if your broker is at a different address:
```cpp
mqtt.setServer("raspberrypi.local", 1883);
```

#### Sensor Calibration
The moisture sensor is calibrated for specific air and water values. Adjust these in `main.cpp` if needed:
```cpp
const int airVal = 2600;    // Sensor reading in dry air
const int waterVal = 1150;  // Sensor reading in water
```

### 2. MQTT Broker Setup

Install Mosquitto on your Raspberry Pi (or other device):
```bash
sudo apt-get update
sudo apt-get install mosquitto mosquitto-clients
```

Enable WebSocket support by editing `/etc/mosquitto/mosquitto.conf`:
```
listener 1883
protocol mqtt

listener 9001
protocol websockets
```

Restart Mosquitto:
```bash
sudo systemctl restart mosquitto
```

### 3. Web Dashboard

The web dashboard is a static HTML/JavaScript application that runs in your browser.

1. Update the MQTT broker address in `esp_web/index.js`:
```javascript
const client = mqtt.connect("ws://raspberrypi:9001", {
    reconnectPeriod: 2000,
    keepalive: 60,
    connectTimeout: 15000,
});
```

2. Serve the files using any web server:
```bash
cd esp_web
python3 -m http.server 8080
```

3. Open your browser to `http://localhost:8080`

### 4. Python MQTT Client (Optional)

For testing and monitoring MQTT messages:

```bash
cd esp_web
pip install paho-mqtt
python plant_sensor_back.py
```

Update the broker address in the script if needed:
```python
PI = "raspberrypi"  # Change to your MQTT broker's hostname/IP
```

## Usage

### Web Dashboard Features

- **Real-time Updates**: View current soil moisture levels and timestamps
- **Grow Light Control**:
  - Toggle power on/off
  - Adjust brightness (0-255)
  - Set schedules for automatic operation
- **Device Naming**: Assign custom names to your plants
- **Schedule Configuration**: Set start and end times for automatic grow light operation
- **Manual Override**: Temporarily override scheduled settings (15ms override period)

### MQTT Topics

#### Status Topic (Published by ESP32)
```
plants/{DEVICE_ID}
```
Payload example:
```json
{
  "moisture": 65,
  "device_id": "000000000000",
  "power": true,
  "effective": true,
  "brightness": 255,
  "name": "Basil",
  "schedule": {
    "enabled": true,
    "start": "07:30",
    "end": "22:00"
  },
  "timestamp": "2026-02-18 12:30:45"
}
```

#### Command Topic (Subscribed by ESP32)
```
plants/{DEVICE_ID}/cmd
```
Command examples:
```json
{"action": "update"}                           // Request immediate status update
{"name": "Basil"}                             // Set device name
{"power": true}                               // Turn on/off
{"toggle": true}                              // Toggle power state
{"brightness": 128}                           // Set brightness (0-255)
{"brightness": 50, "asRaw255": false}         // Set brightness as percentage (0-100)
{"schedule": {"enabled": true, "start": "07:30", "end": "22:00"}}  // Configure schedule
```

## Architecture

```
┌─────────────┐      WiFi       ┌──────────────┐
│   ESP32     │◄────────────────►│ WiFi Router  │
│  + Sensors  │                  └──────┬───────┘
└─────────────┘                         │
                                        │
┌─────────────┐                         │
│ Grow Light  │                         │
│  (PWM)      │                         │
└─────────────┘                         │
                                        │
                    MQTT                │
┌─────────────┐   (1883/9001)   ┌──────┴───────┐
│   Web       │◄────────────────►│   MQTT       │
│  Dashboard  │                  │   Broker     │
└─────────────┘                  │(Raspberry Pi)│
                                 └──────────────┘
┌─────────────┐                         │
│   Python    │◄────────────────────────┘
│   Client    │
└─────────────┘
```

## Project Structure

```
plant_sensor/
├── esp_code/               # ESP32 firmware (PlatformIO project)
│   ├── src/
│   │   └── main.cpp       # Main ESP32 application
│   ├── include/           # Header files
│   ├── lib/               # Local libraries
│   ├── test/              # Unit tests
│   └── platformio.ini     # PlatformIO configuration
│
└── esp_web/               # Web dashboard and tools
    ├── index.html         # Main HTML page
    ├── index.js           # JavaScript for MQTT and UI
    ├── styles.css         # Custom styles
    ├── plant_sensor_back.py  # Python MQTT test client
    └── imgs/              # Images (plant emoji)
        ├── plant_emoji.svg
        ├── plant_emoji.pdf
        └── plant_emoji.eps
```

## Dependencies

### ESP32 Firmware
- PlatformIO platform: `espressif32`
- Framework: Arduino
- Libraries:
  - `WiFiManager` (v2.0.17) - WiFi configuration portal
  - `PubSubClient` (v2.8) - MQTT client
  - `ArduinoJson` (v6.21.3) - JSON parsing/serialization

### Web Dashboard
- Bootstrap 5.3.8 - UI framework
- jQuery 3.7.1 - DOM manipulation
- MQTT.js - MQTT WebSocket client

### Python Client
- `paho-mqtt` - MQTT client library

## Troubleshooting

### ESP32 Won't Connect to WiFi
1. Hold the reset button and check serial output for WiFi manager AP name
2. Connect to the `plant-sensor-XXXX` network (password: `plants123`)
3. Configure WiFi through the captive portal
4. If portal times out after 5 minutes, reset the device to try again

### MQTT Connection Issues
1. Verify MQTT broker is running: `mosquitto -v`
2. Test MQTT connectivity: `mosquitto_sub -h raspberrypi -t plants/# -v`
3. Check that the ESP32 can reach the broker (ping test)
4. Verify ports 1883 (MQTT) and 9001 (WebSocket) are open

### Web Dashboard Not Updating
1. Check browser console for errors
2. Verify WebSocket connection to MQTT broker
3. Ensure MQTT broker has WebSocket support enabled on port 9001
4. Check that you're subscribed to the correct topics (`plants/+`)

### Moisture Readings Incorrect
1. Calibrate sensor by updating `airVal` and `waterVal` in `main.cpp`
2. Measure sensor output in dry air and in water
3. Upload new calibration values to ESP32

## License

This project is open source and available for personal and educational use.

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.
