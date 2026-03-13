

## 5.1 Pugh Chart

The **Pugh chart method** is used to evaluate different design concepts by comparing them with a reference design called the **datum**.

Each alternative design is compared based on predefined objectives.

### Evaluation Symbols

| Symbol | Meaning |
|------|------|
| ++ | Much better than datum |
| + | Better than datum |
| 0 | Same as datum |
| - | Worse than datum |
| -- | Much worse than datum |

The following objectives were considered:

- Safety  
- Ease of use  
- Portability  
- Use of standard parts  
- Cost  

---

# 5.1.1 Assignment of Weights

| Objective | Weight |
|-----------|--------|
| Safety | 7 |
| Ease of use | 6 |
| Portability | 5 |
| Use of standard parts | 8 |
| Cost | 7 |

Higher weights indicate greater importance in the design evaluation.

---

# 5.1.2 Pugh Chart for Alternative Designs

Design 1 is used as the **Datum (Reference Design)**.

| Design Objective | Weight | Design 1 (Datum) | Design 2 | Design 3 | Design 4 | Design 5 |
|---|---|---|---|---|---|---|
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

| Objective | Score | Justification |
|----------|------|--------------|
| Safety | 0 | Taken as reference design |
| Ease of use | 0 | Same as datum |
| Portability | 0 | Same as datum |
| Use of standard parts | 0 | Same as datum |
| Cost | 0 | Same as datum |

---

## Design 2

| Objective | Score | Justification |
|----------|------|--------------|
| Safety | 0 | Same as reference |
| Ease of use | +12 | Advanced design improves usability |
| Portability | +5 | Compact structure reduces weight |
| Use of standard parts | -8 | More specialized parts used |
| Cost | +7 | Slightly expensive due to ESP32 sensors |

---

## Design 3

| Objective | Score | Justification |
|----------|------|--------------|
| Safety | -7 | Lower safety due to three-leg structure |
| Ease of use | -12 | Difficult to balance |
| Portability | +5 | Compact and easy to carry |
| Use of standard parts | +8 | Mostly standard parts used |
| Cost | 0 | Similar cost as reference |

---

## Design 4

| Objective | Score | Justification |
|----------|------|--------------|
| Safety | -14 | Risk due to battery heating |
| Ease of use | -6 | Handling becomes complex |
| Portability | -5 | Large structure reduces portability |
| Use of standard parts | -8 | Some parts are not standardized |
| Cost | +14 | Higher cost due to size and battery |

---

## Design 5

| Objective | Score | Justification |
|----------|------|--------------|
| Safety | -7 | Moderate safety due to high power usage |
| Ease of use | +12 | Stable structure improves usability |
| Portability | -5 | Larger structure reduces portability |
| Use of standard parts | 0 | Same as reference |
| Cost | +7 | Expensive due to multiple sensors |

---

# 5.2 Selected Design

| Design | Total Score |
|------|------|
| Design 1 | 0 |
| **Design 2** | **16** |
| Design 3 | -22 |
| Design 4 | -13 |
| Design 5 | 7 |

### Selected Concept: **Design 2**

Design 2 achieved the **highest overall score**, making it the most suitable concept.

---

# 5.3 Product Architecture

The spider robot consists of the following subsystems:

### Locomotion System
- Servo motors  
- Linkage mechanisms  
- Spider leg structure  

### Control System
- Arduino Mega microcontroller  
- Servo driver module  

### Sensing System
- HC-SR04 ultrasonic sensors  

### Communication System
- Wireless communication module  

### Power System
- Lithium battery pack  
- Power distribution unit  

### Structural System
- Carbon fiber frame  
- 3D printed PLA components  

---

# 5.4 Function Clustering

| Cluster | Functions |
|------|------|
| Locomotion Cluster | Leg movement and walking |
| Sensing Cluster | Obstacle detection |
| Control Cluster | Decision making and motion control |
| Communication Cluster | Data exchange |
| Power Cluster | Energy storage and distribution |

---

# 5.5 Interaction Between Subsystems

Interaction analysis determines how subsystems interact with each other.

Three types of interactions were considered:

- **Spatial interaction** – physical placement  
- **Data interaction** – exchange of signals or information  
- **Material interaction** – transfer of materials or energy  

---

## Subsystem 1 Interaction

| Interaction Type | Subsystem 2 | Subsystem 3 |
|---|---|---|
| Spatial | Yes | Yes |
| Data | Yes | No |
| Material | No | No |

---

## Subsystem 2 Interaction

| Interaction Type | Subsystem 1 | Subsystem 3 |
|---|---|---|
| Spatial | Yes | Yes |
| Data | Yes | Yes |
| Material | No | No |

---

## Subsystem 3 Interaction

| Interaction Type | Subsystem 1 | Subsystem 2 |
|---|---|---|
| Spatial | Yes | Yes |
| Data | Yes | No |
| Material | No | No |

---

# Conclusion

The **Pugh Chart evaluation** helped compare multiple spider robot designs systematically.

Among the alternatives, **Design 2 achieved the highest score**, indicating the best balance between safety, usability, portability, and cost.

The subsystem interaction analysis also confirms a clear and modular architecture for the final robot design.