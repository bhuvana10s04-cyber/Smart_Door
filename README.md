# Smart_Door
🚪 AI-Based Smart Door Automation System

📌 Project Overview

The AI-Based Smart Door Automation System is an intelligent door automation prototype that uses Artificial Intelligence (AI), computer vision, and IoT technology to automate door access based on human presence detection.

The system uses a laptop camera to capture images and a YOLO-based AI model to identify whether a person is present. Based on the detection result, commands are transmitted through the MQTT communication protocol to an ESP32 microcontroller simulated in Wokwi. The ESP32 controls a servo motor to automatically open or close the door.

This project demonstrates the integration of AI-powered object detection with IoT-based hardware automation.

🎯 Objectives

- To detect human presence using a camera and AI-based computer vision.
- To automate door opening and closing based on detection results.
- To establish communication between Google Colab and ESP32 using MQTT.
- To demonstrate the practical application of AI and IoT in smart home automation.

⚙️ Technologies Used

Technology| Purpose
Python| Programming and AI integration
Google Colab| Running the AI detection system
YOLOv8| Person detection
OpenCV| Image processing and camera integration
MQTT| Communication between Colab and ESP32
ESP32| Microcontroller for door automation
Wokwi| Hardware simulation
Servo Motor (SG90)| Door opening and closing mechanism
LEDs| Door status indication

🔄 Working Principle

1. Image Capture: The laptop camera captures an image of the surrounding environment.
2. Person Detection: The YOLOv8 model processes the captured image and identifies whether a person is present.
3. Command Generation: Based on the detection result, the system generates an appropriate command.
4. MQTT Communication: The command is transmitted through MQTT to the ESP32.
5. Door Automation:
   - When a person is detected, the servo motor rotates to 90°, opening the door. The green LED turns ON.
   - When no person is detected, the servo motor returns to 0°, closing the door. The red LED turns ON.

🏗️ System Architecture

Laptop Camera → Google Colab → YOLOv8 AI Model → MQTT Broker → ESP32 → Servo Motor → Smart Door

🔌 Hardware Components

- ESP32 Development Board
- SG90 Servo Motor
- Red LED
- Green LED
- 220Ω Resistors
- Connecting wires

💻 Software Requirements

- Python 3
- Google Colab
- Wokwi Simulator
- OpenCV
- Ultralytics YOLO
- Paho MQTT Client
- ESP32 Arduino Libraries:
  - ESP32Servo
  - PubSubClient

🌟 Key Features

- AI-based human presence detection.
- Automated door opening and closing.
- Wireless MQTT-based communication.
- Real-time hardware response to detection commands.
- Simulated IoT implementation using Wokwi.

🚀 Applications

- Smart homes
- Automated office entrances
- Smart buildings
- Contactless door automation
- IoT-based access automation prototypes

🔮 Future Enhancements

- Continuous real-time person detection instead of individual image capture.
- Integration with physical door hardware.
- Face recognition and authorized-user verification.
- Mobile application for remote monitoring and control.
- Additional safety mechanisms to prevent accidental door closure.

👩‍💻 Project Status

Completed – Working Prototype

The prototype successfully demonstrates person detection using YOLOv8, MQTT-based communication, and automatic door control through an ESP32 and servo motor in the Wokwi simulation environment.

---

Built as part of the Week 4 Challenge – AI and IoT Integration.
