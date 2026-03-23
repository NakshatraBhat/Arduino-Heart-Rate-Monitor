# ❤️ Heart Beat Monitoring System

## 📌 Overview
This project is a real-time Heart Beat Monitoring System built using **Arduino** and **C++**, and simulated in **Proteus 8 Professional**. It acquires analog data from a heartbeat sensor, processes it to calculate accurate Beats Per Minute (BPM), and displays the live metrics via serial communication. It also features an automated safety mechanism that triggers a visual LED alert when the heart rate exceeds a predefined threshold.

## 🚀 Features
* **Real-Time BPM Calculation:** Dynamically maps raw analog sensor inputs (0-1023) to human heart rate ranges (72-101 BPM).
* **Serial Terminal Output:** Live continuous display of heart rate data for monitoring.
* **Automated Safety Alert:** A threshold-triggered visual alarm (Red LED) activates immediately if the BPM exceeds the safe limit (100 BPM).
* **Simulation Ready:** Fully designed circuit schematic ready for testing in Proteus.

## 🛠️ Tech Stack & Tools
* **Hardware:** Arduino Uno R3, Heartbeat Sensor, Red LED, Potentiometer (for simulation).
* **Software:** Arduino IDE, Proteus 8 Professional.
* **Language:** C++ / Arduino Framework.

## 🔌 Circuit Connections
| Component | Arduino Pin | Description |
| :--- | :--- | :--- |
| **Heartbeat Sensor** | `A0` | Reads analog pulse data |
| **Red LED** | `Pin 13` | Acts as the high BPM warning indicator |

## 💻 How to Run the Simulation
1. Clone this repository to your local machine.
2. Open the `.ino` file in the **Arduino IDE** and compile it to generate the `.hex` file.
3. Open the `.pdsprj` file in **Proteus 8 Professional**.
4. Double-click the Arduino Uno component in Proteus and load the compiled `.hex` file.
5. Run the simulation and open the Virtual Terminal to see live BPM readings!

## 🧠 Future Scope (AI & ML Integration)
As an AI & ML engineering student, future iterations of this project could include:
* Logging historical BPM data to a database (like PostgreSQL).
* Applying predictive analytics to forecast abnormal heart rate trends before they happen.

---
*Created by [Nakshatra Bhat](https://www.linkedin.com/in/nakshatra-bhat-9334463a2/)*
