# 🕸️ Project: Bio-Inspired Locomotion (Spider-Bot)
> **Engineering Exploration | 1st Year Undergraduate Project**

---

## 📍 Navigation Menu
| Quick Links | Project Phases | Technical Analysis |
| :--- | :--- | :--- |
| [1. Brainstorming](#-brainstorming--design-evolution) | [4. Concept Generation](#-concept-generation) | [5.3 Product Architecture](#53-product-architecture) |
| [2. Research Sources](#-research--information-sources) | [5. Pugh Chart Analysis](#-pugh-chart) | [5.4 Function Clustering](#54-function-clustering) |
| [3. Technical Specs](#-technical-specifications) | [5.2 Selected Design](#52-selected-design) | [5.5 Subsystem Interaction](#55-interaction-between-subsystems) |

---

## 🧠 Brainstorming & Design Evolution
Our engineering process followed a **"Narrowing the Funnel"** approach. We arrived at the spider-bot through comparative analysis of bio-inspired models.

### 🦋 Phase 1: The Butterfly
* **Focus:** Wing-beat frequency and lift-to-weight ratios.
* **Engineering Pivot:** Material science constraints for ultra-lightweight actuators were outside our 1st-year scope.

### 🐜 Phase 2: The Ant
* **Focus:** Tripod gait and high-stability transport.
* **Engineering Pivot:** While stable, we required the more complex articulation of arachnids for versatile terrain navigation.

### 🕷️ Phase 3: The Spider (Selected)
* **The Decision:** Chosen for the perfect balance between **kinematic complexity** and **structural redundancy**.

---

## 🔍 Research & Information Sources

### 🎥 Source Analysis 1: RC Butterfly
* **Link:** [https://youtu.be/eLTltRwuGW8](https://youtu.be/eLTltRwuGW8)
* **Insight:** Explored gear-reduction systems and power-to-weight optimization.

### 🎥 Source Analysis 2: Robotic Ant
* **Link:** [https://youtu.be/O5o5ygIfeLc](https://youtu.be/O5o5ygIfeLc)
* **Insight:** Analyzed rotational-to-linear conversion via single-motor drive shafts.

### 🎥 Source Analysis 3: AI Spider (Sesame)
* **Link:** [https://youtu.be/mdVQwNoq1Eo](https://youtu.be/mdVQwNoq1Eo)
* **Insight:** Integration of ESP32 and modular code architecture for advanced AI interaction.

---

## 📊 Concept Generation & Selection

### 📈 5. Pugh Chart
The Pugh Matrix was utilized to evaluate our generated concepts against a baseline (The Ant Model).

#### 5.1 Justifications for Score Given
* **Mobility (+):** The Spider design scored higher due to independent leg control.
* **Cost (-):** Increased servo count leads to higher component costs.
* **Durability (+):** 3D printed hexapod frames offer better structural redundancy.

#### 5.2 Selected Design
The **3-DOF Hexapod Spider** was selected as the optimal design for terrain adaptability and ease of programming using Inverse Kinematics.

---

## 🏗️ 5.3 Product Architecture
Our architecture is organized into a modular framework to allow for independent testing of hardware and software.

#### 5.4 Function Clustering
* **Locomotion Cluster:** Servos, Leg Linkages, CoG management.
* **Intelligence Cluster:** ESP32, Python Companion App, JSON API.
* **Power Cluster:** Li-ion source, PCA9685 PWM Driver.

#### 5.5 Interaction Between Subsystems
The **Control Subsystem** sends PWM signals to the **Locomotion Subsystem**, while the **Power Subsystem** provides a stabilized 5V rail to prevent jitter during high-torque movements.

---

> [!TIP]
> **Navigation Tip:** You can click the "Outline" icon at the top right of this file on GitHub to see this menu as a persistent sidebar.