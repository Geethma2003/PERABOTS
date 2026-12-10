# PeraBots 2026: The Nine Seals of Pera – Autonomous Robot

Autonomous mobile robot designed for the **PeraBots 2026 University Category Final Round** (Department of Electrical & Electronic Engineering, University of Peradeniya).

## 🎯 Mission Overview
The robot autonomously navigates three connected arena sections ($2.44\text{ m} \times 3.66\text{ m}$ total):
1. **Trial 1 (Fallen Stones):** Obstacle avoidance through $10\text{ cm}$ cubes.
2. **Trial 2 (Labyrinth of Hidden Signs):** $9 \times 4$ maze exploration, detecting blue/green dead-end tiles, and counting left/right turns along the shortest path.
3. **Trial 3 (The Nine-Point Board):** Solving the $3 \times 3$ magic-square board layout, selecting the loyal clan's piece (Blue Cylinder or Green Cube), placing it in the winning cell, and reaching the END zone.

## 🤖 Hardware Specifications
* **Dimensions:** Fits within $20\text{ cm} \times 20\text{ cm} \times 20\text{ cm}$ limit
* **Microcontroller:** [e.g., ESP32 / Arduino Mega / STM32]
* **Drive System:** [e.g., 2x N20 DC Gear Motors + TB6612FNG Driver]
* **Sensors:**
  * Line Tracking: [e.g., 5-channel IR Array]
  * Wall / Obstacle Detection: [e.g., 3x VL53L0X ToF / HC-SR04]
  * Tile Color Detection: [e.g., TCS34725 RGB Color Sensor]
* **Actuator / Gripper:** [e.g., Micro Servo Parallel Gripper]
* **Power Supply:** 2S 18650 Li-ion Battery Pack ($7.4\text{ V}$) with dedicated calibration push-button

## 🛠️ Setup & Calibration
1. Clone this repository:
   ```bash
  [ git clone [https://github.com/](https://github.com/)<your-username>/perabots-2026-robot.git](https://github.com/Geethma2003/PERABOTS.git)
