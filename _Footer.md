# 🕸️ Project: Bio-Inspired Locomotion (Spider-Bot)
**Engineering Exploration | 1st Year Undergraduate Project**

---

## 🧠 Brainstorming & Design Evolution
Our engineering journey followed a **"Narrowing the Funnel"** methodology. We analyzed various biological locomotion models, weighing their mechanical advantages against our technical constraints.

### 🦋 Phase 1: The Butterfly (Aerial Exploration)
* **Initial Thought:** We explored micro-aerial vehicles (MAVs) focusing on high-frequency oscillating wing mechanisms.
* **Engineering Pivot:** After analyzing bionic flight mechanics (Source 1), we realized the material science required for ultra-lightweight actuators and flight-stabilization sensors was beyond our current hardware scope.

### 🐜 Phase 2: The Ant (Hexapod Basics)
* **Initial Thought:** We moved to terrestrial models, specifically studying the tripod gait of ants for high-stability ground transport.
* **Engineering Pivot:** While stable, the mechanical linkage system of the ant (Source 2) lacked the agility required for omnidirectional movement. We decided to transition to a more versatile arachnid-inspired model.

### 🕷️ Phase 3: The Spider (Final Selection)
* **The Decision:** We settled on a **Spider-Bot (Hexapod/Octopod)** configuration. This model offers a perfect balance between kinematic complexity and structural redundancy, allowing us to implement independent servo control for each limb.

---

## 🔍 Research & Information Sources
These resources were instrumental in defining our mechanical design, gait patterns, and control logic.

### 🎥 Source Analysis 1: RC Bionic Butterfly Mechanics
* **Resource Link:** [https://youtu.be/eLTltRwuGW8](https://youtu.be/eLTltRwuGW8)
* **Technical Insights:** * Analyzed coreless motor propulsion and lightweight carbon-fiber frameworks. 
    * Learned the critical importance of **power-to-weight ratios** in mobile robotics.

### 🎥 Source Analysis 2: Robotic Ant Assembly & Programming
* **Resource Link:** [https://youtu.be/O5o5ygIfeLc](https://youtu.be/O5o5ygIfeLc)
* **Technical Insights:** * Evaluated rotational-to-linear conversion via mechanical linkages. 
    * Studied the limitations of single-motor drive systems versus independent joint actuation.

### 🎥 Source Analysis 3: AI Integration & Modular Design
* **Resource Link:** [https://youtu.be/mdVQwNoq1Eo](https://youtu.be/mdVQwNoq1Eo)
* **Technical Insights:** * **System Architecture:** Explored the use of the ESP32 chip for local control combined with external Python-based processing for high-level tasks [00:00:50].
    * **Network Logic:** Investigated Wi-Fi API structures for sending structured JSON command blocks to the robot [00:04:32].
    * **Engineering Takeaway:** This research shifted our focus toward a **modular code architecture**, allowing for future AI-driven interactions.

---

## 🛠️ Proposed Technical Specifications
> [!NOTE]
> Based on our research, the following hardware stack has been selected for the prototype phase.

| Component | Specification | Purpose |
| :--- | :--- | :--- |
| **Microcontroller** | ESP32 / Arduino Uno | Central processing and Wi-Fi comms |
| **Actuators** | MG90S Metal Gear Servos | Independent leg articulation (3-DOF) |
| **Power Supply** | 7.4V Li-ion / External 5V | High-torque power delivery |
| **Driver** | PCA9685 PWM Driver | Managing 12-18 servo signals |

---

## ⚠️ Identified Engineering Challenges
> [!IMPORTANT]
> **Kinematic Complexity:** Implementing Inverse Kinematics (IK) will be necessary to ensure fluid movement across uneven surfaces.

> [!CAUTION]
> **Current Draw:** Powering 12+ servos simultaneously requires a dedicated power rail to prevent microcontroller brownouts.

---

## 🚀 Project Milestones
- [x] Initial Brainstorming & Research
- [ ] CAD Design & 3D Printing of Chassis
- [ ] Circuit Assembly & Servo Calibration
- [ ] Gait Programming & Testing