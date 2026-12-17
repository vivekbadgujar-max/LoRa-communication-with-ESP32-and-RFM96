# LoRa Wireless Communication Using ESP32 and RFM96

## Project Overview
This project demonstrates point-to-point wireless communication using two ESP32 boards and RFM96 LoRa transceiver modules.

The system consists of a transmitter and a receiver. The transmitter sends messages wirelessly, and the receiver receives and displays the messages along with the RSSI (Received Signal Strength Indicator) value.

## Hardware Components
- ESP32 Development Boards (2)
- RFM96 LoRa Modules (2)
- Antennas
- Jumper Wires
- USB Cables

## Software Requirements
- Arduino IDE
- ESP32 Board Package
- LoRa Library

## Project Structure
- `Sending/` – Transmitter code.
- `Receving/` – Receiver code.
- `images/` – Project photographs and testing results.

## Working Principle
1. The transmitter initializes the LoRa module.
2. It generates a message with an increasing counter.
3. The message is transmitted wirelessly.
4. The receiver receives the transmitted packet.
5. The received message and RSSI value are displayed on the Serial Monitor.

## Applications
- Wireless Sensor Networks
- IoT Applications
- Remote Monitoring
- Smart Agriculture
- Industrial Communication

## Future Scope
- Integration of temperature and humidity sensors.
- Multiple LoRa communication nodes.
- Real-time monitoring dashboard.
- Long-range environmental monitoring.

## Author
Vivek Badgujar

## License
This project is available under the MIT License.
