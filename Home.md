🏠 Home (Main Page)
Welcome to the PopMatic Wiki 🎉

PopMatic is a graduation project that automates the preparation of flavored popcorn cups. It combines embedded systems, mechatronics, and IoT to deliver a smart, consistent, and efficient solution for small-scale food automation.

📂 Wiki Sections:

Overview

Problem Statement & Objectives

Hardware Components

Features

Challenges

Future Work

Web Application

Conclusion

📖 Overview (Overview.md)

PopMatic is an automated popcorn production system developed at An-Najah National University.
It prepares popcorn from kernel dispensing to serving in cups with minimal human intervention.
The system integrates Arduino Mega for control and ESP32 for IoT connectivity, showing how academic knowledge can be applied in real-world automation.

🎯 Problem Statement & Objectives (Problem-Objectives.md)

Problem: Traditional popcorn preparation requires multiple manual steps that are time-consuming and error-prone.

Objectives:

Automate the process of popcorn preparation.

Provide multiple flavor options.

Deliver real-time feedback via LCD.

Enable remote monitoring and control via web app.

Ensure safe and efficient operation with sensors and relays.

⚙️ Hardware Components (Hardware.md)

Cooking Pot + 1500W Heater – Pops the corn.

Arduino Mega 2560 – Main controller.

ESP32 – IoT connectivity.

NEMA17 + A4988 – Dispenses corn.

NEMA34 + TB6600 – Tilts pot for pouring.

DC Motors – Mixing and conveyor.

Servo Motors – Dispense salt & paprika.

Oil Pump + Pipes – Deliver oil.

Relay Modules – Switch heater, fan, pump, DVD safely.

DVD Drive Mechanism – Pushes cups to conveyor.

Conveyor Belt – Transports cups.

IR Sensor – Detects cup position.

Ultrasonic Sensor – Measures corn level.

LCD + Keypad – User interface.

12V Fan – Removes smoke.

Power Supply – Stable current.

RFID – Optional payment.

Container Dispensers – Hold and release ingredients.

🌟 Features (Features.md)

Payment before order using RFID.

Automated mixing with DC motor.

Smoke cleaning with fan.

Real-time stage feedback via LCD.

Multiple operation modes for flavors.

Remote monitoring and control through IoT web app.

🚧 Challenges (Challenges.md)

Short development timeline.

Pot design failure causing delays.

Cup dispenser required custom design.

IR sensor noise and calibration issues.

Dense wiring causing interference.

🔮 Future Work (FutureWork.md)

Add more flavors and toppings.

Improve cup handling (replace DVD drive).

Automatic cleaning system inside pot.

Support multiple cup sizes.

Stronger ventilation fans.

Full-featured mobile app with alerts.

Food-safe certification.

AI-based quality control.

📲 Web Application (WebApp.md)

A simple web interface built with ESP32 allows:

Selecting operation modes remotely.

Monitoring corn levels in real-time.

Tracking system stages during production.

This demonstrates the role of IoT (Internet of Things) in food automation.

✅ Conclusion (Conclusion.md)

PopMatic demonstrates how embedded systems and IoT can solve real-world problems by automating popcorn preparation from start to finish.
It proves that a low-cost, student-built prototype can achieve consistency, efficiency, and innovation, while also laying a foundation for future industrial applications.