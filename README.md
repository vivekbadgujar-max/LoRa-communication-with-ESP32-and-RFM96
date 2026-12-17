# 📡 LoRa Wireless Communication Using ESP32 and RFM96

<p align="center">
  <img src="images/Project_Picture.jpeg" width="600" alt="LoRa Wireless Communication Project">
</p>

<h3 align="center">🚀 Point-to-Point Wireless Data Communication</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-ESP32-blue?logo=espressif" />
  <img src="https://img.shields.io/badge/Technology-LoRa-green" />
  <img src="https://img.shields.io/badge/Language-C%2B%2B-orange?logo=cplusplus" />
  <img src="https://img.shields.io/badge/IDE-Arduino-00979D?logo=arduino" />
  <img src="https://img.shields.io/badge/License-MIT-yellow" />
</p>

---

## 📖 About The Project

This project demonstrates **point-to-point wireless communication** using two ESP32 development boards and RFM96 LoRa transceiver modules.

The system consists of two devices:

- 📤 **Transmitter:** Sends wireless messages containing "Hello" followed by an increasing counter.
- 📥 **Receiver:** Receives the transmitted messages and displays the received data along with the RSSI (Received Signal Strength Indicator) value.

The project demonstrates how LoRa technology enables wireless data communication over long distances.

## 🎯 Project Objectives

- 📡 Understand LoRa wireless communication.
- 🔗 Establish communication between two ESP32 devices.
- 📤 Transmit and receive data wirelessly.
- 📶 Monitor signal strength using RSSI.
- ⚡ Explore IoT-based wireless communication.

## 🛠️ Hardware Requirements

| Component | Quantity |
|---|---:|
| ESP32 Development Board | 2 |
| RFM96 LoRa Module | 2 |
| LoRa Antenna | 2 |
| Jumper Wires | As required |
| USB Cable | 2 |

## 💻 Software Requirements

- Arduino IDE
- ESP32 Board Package
- LoRa Library

## 🔄 System Architecture

```text
  📤 TRANSMITTER
       |
     ESP32
       |
    RFM96
       |
       |  📡 LoRa Wireless Signal
       |
    RFM96
       |
     ESP32
       |
  📥 RECEIVER
       |
   Serial Monitor
```

## ⚙️ Working Principle

1. 🔌 Both ESP32 boards initialize their respective LoRa modules.
2. 📝 The transmitter generates a message with an increasing counter.
3. 📡 The message is transmitted wirelessly using LoRa.
4. 📥 The receiver detects and reads the incoming packet.
5. 📶 The received message and RSSI value are displayed on the Serial Monitor.

## 📸 Project Demonstration

### 🔌 Hardware Setup
![Project Picture](images/Project_Picture.jpeg)

### 📤 Transmitter Output
![Sending Port](images/Sending_port.png)

![Sending Test](images/Sending_test.png)

### 📥 Receiver Output
![Receiving Port](images/Receiving_port.png)

![Receiving Test](images/Receiving_test.png)

## 📂 Project Structure

```text
LoRa-communication-with-ESP32-and-RFM96/
│
├── 📁 Sending/
│   └── Sending.ino
│
├── 📁 Receving/
│   └── Receving.ino
│
├── 📁 images/
│   ├── Project_Picture.jpeg
│   ├── Sending_port.png
│   ├── Sending_test.png
│   ├── Receiving_port.png
│   └── Receiving_test.png
│
├── 📄 README.md
└── 📄 LICENSE
```

## 🌍 Applications

- 🌾 Smart Agriculture
- 🏭 Industrial Monitoring
- 🌡️ Wireless Sensor Networks
- 🏠 Smart Home Automation
- 🌐 Internet of Things (IoT)

## 🔮 Future Scope

- 🌡️ Integration of temperature and humidity sensors.
- 📡 Communication between multiple LoRa nodes.
- 📊 Real-time data monitoring dashboard.
- 🌱 Environmental monitoring applications.

## 👨‍💻 Author

**Vivek Badgujar**

🎓 Electronics and Telecommunication Engineering Student

🔗 GitHub: [@vivekbadgujar-max](https://github.com/vivekbadgujar-max)

---

⭐ If you find this project interesting, consider giving this repository a star!

**Thanks for visiting! 😊**
