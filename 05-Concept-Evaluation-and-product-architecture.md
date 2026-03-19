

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

- Stable walking  
- wireless control 
- detect obstacles  
- navigate uneven or rough terrain  
- Cost  

---


    # 5.1.1 Assignment of Weights

## Task 1 - Assign weights to the objectives

| Objectives                         | Weights |
|:----------------------------------|:-------:|
| stable walking                    |    9    |
| wireless control                  |    8    |
| detect obstacles                  |    7    |
| navigate uneven or rough terrain  |    5    |
| Cost                              |    6    |
Higher weights indicate greater importance in the design evaluation.

---


     # 5.1.2 Pugh Chart for Alternative Designs

Design 1 is used as the **Datum (Reference Design)**.

## Task 2: Pugh Chart for 4 Alternative Designs

| Design Objectives                  | Weights | Design 1 | Design 2 | Design 3 | Design 4 | Design 5 |
|-----------------------------------|---------|----------|----------|----------|----------|----------|
| stable walking                    | 9       | 0        | DATUM    | -        | -        | -        |
| wireless control                  | 8       | -        | DATUM    | ++       | +        | +        |
| detect obstacles                  | 7       | 0        | DATUM    | --       | 0        | 0        |
| navigate uneven or rough terrain  | 5       | -        | DATUM    | +        | -        | -        |
| Cost                              | 6       | -        | DATUM    | --       | --       | --       |
| **Score (+)**                     |         | 0        | 0        | 21       | 8        | 8        |
| **Score (-)**                     |         | 19       | 0        | 35       | 26       | 26       |
| **Total**                         |         | -19      | 0        | -14      | -18      | -18      |
---


     # 5.1.3 Justification for the Scores

## Design 1 (Datum)
| Design No. | Objective                        | Score Allocated | Justification for the Score                                                                 |
|------------|----------------------------------|-----------------|---------------------------------------------------------------------------------------------|
| 1          | stable walking                   | 0               | same as reference                                                                           |
| 1          | wireless control                 | -8              | less control since hc 05 bluetooth module with less latency and range rather than wifi      |
| 1          | detect obstacles                 | 0               | same as reference use pir and ultrasonic sensors                                             |
| 1          | navigate uneven or rough terrain | -5              | only cam vision is used which is less accurate than esp 32 module                           |
| 1          | Cost                             | -6              | cost is more since arduino is used                                                           |
---

## Design 2

| Design No. | Objective                        | Score Allocated | Justification for the Score |
|------------|----------------------------------|-----------------|-----------------------------|
| 2          | stable walking                   | 0               | DATUM                       |
| 2          | wireless control                 | 0               | DATUM                       |
| 2          | detect obstacles                 | 0               | DATUM                       |
| 2          | navigate uneven or rough terrain | 0               | DATUM                       |
| 2          | Cost                             | 0               | DATUM                       |

---

## Design 3

| Design No. | Objective                        | Score Allocated | Justification for the Score                                                                 |
|------------|----------------------------------|-----------------|---------------------------------------------------------------------------------------------|
| 3          | stable walking                   | -9              | less stable since it has only 3 legs, it becomes less balancing and hard to control         |
| 3          | wireless control                 | 16              | more accurate control since rf receiver and transmitter used with raspberry pi              |
| 3          | detect obstacles                 | -14             | cannot detect obstacles by its own since only esp32 cam module is used                      |
| 3          | navigate uneven or rough terrain | 5               | it is more controllable in uneven terrains since raspberry pi is used, can be autonomous    |
| 3          | Cost                             | -12             | cost is much higher since raspberry pi and rf modules are costly                            |

---

## Design 4

| Design No. | Objective                        | Score Allocated | Justification for the Score                                                                 |
|------------|----------------------------------|-----------------|---------------------------------------------------------------------------------------------|
| 4          | stable walking                   | -9              | stable walking but risk of collision of legs                                                 |
| 4          | wireless control                 | 8               | more controllable in long range up to 1 km since hc 12 is used                              |
| 4          | detect obstacles                 | 0               | detects obstacles and moving objects using PIR sensors, same as reference                   |
| 4          | navigate uneven or rough terrain | -5              | cannot navigate uneven terrains since it is hard to move 8 legs on rough surfaces           |
| 4          | Cost                             | -12             | cost is too high since 8 legs require 24 servos                                              |

---

## Design 5

| Design No. | Objective                        | Score Allocated | Justification for the Score                                                                 |
|------------|----------------------------------|-----------------|---------------------------------------------------------------------------------------------|
| 5          | stable walking                   | -9              | stable walking but risk of collision of legs                                                 |
| 5          | wireless control                 | 8               | more controllable in long range up to 1 km since hc 12 is used                              |
| 5          | detect obstacles                 | 0               | detects obstacles and moving objects using PIR sensors, same as reference                   |
| 5          | navigate uneven or rough terrain | -5              | cannot navigate uneven terrains since it is hard to move 6 legs on rough surfaces           |
| 5          | Cost                             | -12             | cost is too high since 6 legs require 18 servos                                              |

---

# 5.2 Selected Design

| Design | Total Score |
|------|------|
| Design 1 | -19 |
| **Design 2** | **0** |
| Design 3 | -14 |
| Design 4 | -18 |
| Design 5 | -18 |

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

![WhatsApp Image 2026-03-13 at 1 39 48 PM](https://github.com/user-attachments/assets/11eb636f-4265-421f-beb2-247ddb159bd4)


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
| Spatial | Yes | No |
| Data | Yes | No |
| Material | No | No |

---

## Subsystem 2 Interaction

| Interaction Type | Subsystem 1 | Subsystem 3 |
|---|---|---|
| Spatial | No | No |
| Data | Yes | No |
| Material | No | No |

---

## Subsystem 3 Interaction

| Interaction Type | Subsystem 1 | Subsystem 2 |
|---|---|---|
| Spatial | No | No |
| Data | Yes | Yes |
| Material | No | No |

---

# Conclusion

The **Pugh Chart evaluation** helped compare multiple spider robot designs systematically.

Among the alternatives, **Design 2 achieved the highest score**, indicating the best balance between safety, usability, portability, and cost.

The subsystem interaction analysis also confirms a clear and modular architecture for the final robot design.