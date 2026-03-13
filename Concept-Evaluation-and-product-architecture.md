# 5. Concept Evaluation and Product Architecture

## 5.1 Pugh Chart

The Pugh chart method is used to evaluate multiple design concepts against a reference design (datum).  
Each alternative design is compared with the datum based on defined objectives.

Symbols used in the chart:

| Symbol | Meaning |
|------|------|
| `++` | Much better than datum |
| `+` | Better than datum |
| `0` | Same as datum |
| `-` | Worse than datum |
| `--` | Much worse than datum |

The objectives considered for evaluation are:

- Safety  
- Ease of use  
- Portability  
- Use of standard parts  
- Cost  

Each objective is assigned a weight based on its importance.

---

# 5.1.1 Assignment of Weights

| Objective | Weight |
|-----------|--------|
| Safety | 7 |
| Ease of use | 6 |
| Portability | 5 |
| Use of standard parts | 8 |
| Cost | 7 |

Higher weights indicate greater importance in the design selection process.

---

# 5.1.2 Pugh Chart for Alternative Designs

Design 1 is selected as the **datum (reference design)**.

| Design Objectives | Weight | Design 1 (Datum) | Design 2 | Design 3 | Design 4 | Design 5 |
|------------------|--------|------------------|----------|----------|----------|----------|
| Safety | 7 | 0 | - | -- | - | - |
| Ease of use | 6 | 0 | ++ | -- | - | ++ |
| Portability | 5 | 0 | + | + | - | - |
| Use of standard parts | 8 | 0 | - | - | - | 0 |
| Cost | 7 | 0 | + | 0 | ++ | + |

---

# 5.1.3 Score Calculation

| Design | Score (+) | Score (-) | Total Score |
|------|------|------|------|
| Design 1 | 0 | 0 | 0 |
| Design 2 | 24 | 8 | **16** |
| Design 3 | 5 | 27 | **-22** |
| Design 4 | 15 | 28 | **-13** |
| Design 5 | 19 | 12 | **7** |

---

# 5.1.4 Justification for the Scores

## Design 1 (Datum)
This design is considered as the reference for comparison. All other designs are evaluated relative to this concept.

| Objective | Score | Justification |
|----------|------|--------------|
| Safety | 0 | Taken as reference design |
| Ease of use | 0 | Datum reference |
| Portability | 0 | Datum reference |
| Use of standard parts | 0 | Datum reference |
| Cost | 0 | Datum reference |

---

## Design 2

| Objective | Score | Justification |
|----------|------|--------------|
| Safety | 0 | Same as reference design |
| Ease of use | +12 | Advanced design makes operation easier |
| Portability | +5 | Compact structure reduces weight |
| Use of standard parts | -8 | Uses more specialized components |
| Cost | +7 | Slightly expensive due to ESP32 sensors |

---

## Design 3

| Objective | Score | Justification |
|----------|------|--------------|
| Safety | -7 | Less safety due to three-leg structure |
| Ease of use | -12 | Difficult to operate and balance |
| Portability | +5 | Compact and easy to carry |
| Use of standard parts | +8 | Mostly standard components used |
| Cost | 0 | Similar cost to reference design |

---

## Design 4

| Objective | Score | Justification |
|----------|------|--------------|
| Safety | -14 | Higher risk due to battery heating |
| Ease of use | -6 | More legs increase handling complexity |
| Portability | -5 | Large structure makes transport difficult |
| Use of standard parts | -8 | Components not optimized |
| Cost | +14 | Higher cost due to large size and battery |

---

## Design 5

| Objective | Score | Justification |
|----------|------|--------------|
| Safety | -7 | Moderate safety due to high power usage |
| Ease of use | +12 | Stable due to carbon fiber structure |
| Portability | -5 | Larger body reduces portability |
| Use of standard parts | 0 | Same as reference design |
| Cost | +7 | Higher cost due to multiple sensors |

---

# 5.2 Selected Design

From the Pugh chart evaluation:

| Design | Total Score |
|------|------|
| Design 1 | 0 |
| **Design 2** | **16** |
| Design 3 | -22 |
| Design 4 | -13 |
| Design 5 | 7 |

### ✅ Selected Concept: **Design 2**

Design 2 achieves the **highest positive score**, indicating that it provides the best balance between safety, usability, portability, and cost compared to the other alternatives.

---

# 5.3 Product Architecture

The selected design is structured into the following subsystems:

1. **Locomotion System**
   - Servo motors
   - Linkage mechanisms
   - Spider-leg structure

2. **Control System**
   - Arduino Mega microcontroller
   - Servo driver module

3. **Sensing System**
   - HC-SR04 ultrasonic sensors
   - Environmental detection components

4. **Communication System**
   - Wireless communication module (WiFi/Bluetooth)

5. **Power System**
   - Lithium battery pack
   - Power distribution unit

6. **Structural System**
   - Carbon fiber frame
   - 3D printed PLA connectors

---

# 5.4 Function Clustering

The system functions are grouped into clusters for better modular design.

| Cluster | Functions |
|-------|-----------|
| Locomotion Cluster | Leg movement, walking mechanism |
| Sensing Cluster | Obstacle detection |
| Control Cluster | Decision making and motion control |
| Communication Cluster | Data exchange with external device |
| Power Cluster | Energy storage and distribution |

---

# 5.5 Interaction Between Subsystems

The subsystems interact as follows:

1. Sensors collect environmental data.
2. Sensor data is sent to the **Arduino controller**.
3. The controller processes the data and determines movement commands.
4. Commands are sent to **servo drivers and motors**.
5. Communication module transmits system status externally.
6. The power system supplies energy to all components.

---

# Conclusion

Using the Pugh chart method allowed systematic evaluation of multiple spider-robot design concepts.  
Among the five alternatives, **Design 2 demonstrated the best overall performance**, making it the most suitable concept for implementation. further development.