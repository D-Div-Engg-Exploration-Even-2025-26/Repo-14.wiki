# Power Supply Calculation

## Components Used

| Component | Quantity | Current Consumption |
|------------|------------|-------------------|
| ESP32 | 1 | 240 mA |
| DHT11 Sensor | 1 | 2.5 mA |
| BMP Sensor | 1 | 1 mA |
| HC-SR04 Ultrasonic Sensor | 1 | 15 mA |
| MG996R Servo Motor | 1 | 800 mA (Average) |

## Total Current Requirement

**Total Current = 240 + 2.5 + 1 + 15 + 800**

**Total Current = 1058.5 mA**

**Total Current ≈ 1.06 A**

## Power Consumption

### Formula

P = V × I

### Calculation

P = 5 × 1.06

P = 5.3 W

### Result

**Total Power Consumption = 5.3 W**

## Adapter Rating

| Parameter | Value |
|------------|--------|
| Adapter Voltage | 5 V |
| Adapter Current | ______ A |
| Adapter Power | 5 × Adapter Current |

### Example (5V, 2A Adapter)

Adapter Power = 5 × 2

Adapter Power = 10 W

## Conclusion

The total power consumption of the spider robot is approximately **5.3 W**. Therefore, a **5V adapter with a current rating greater than 1.5A** is sufficient for reliable operation.

---

# Motor Sizing Calculation (MG996R Servo)

## Servo Specifications

| Parameter | Value |
|------------|------------|
| Servo Model | MG996R |
| Operating Voltage | 4.8V – 7.2V |
| Rated Torque @ 6V | 11 kg·cm |
| Servo Weight | 55 g |

## Known Design Parameters

| Parameter | Symbol | Value |
|------------|------------|------------|
| Number of Legs | n | 8 |
| Number of Servos | N | 1 |
| Acrylic Sheet Thickness | t | 4 mm |
| Estimated Acrylic Structure Weight | W_acrylic | 417 g |
| Servo Weight | W_servo | 55 g |

## Parameters Required for Complete Motor Sizing

| Parameter | Symbol | Value |
|------------|------------|------------|
| Total Robot Weight | W | ______ |
| Crank Radius | r | ______ |
| Distance from Servo Shaft to Foot | L | ______ |
| Walking Speed | v | ______ |
| Load per Leg | F_leg | ______ |

## Weight Estimation

Estimated Acrylic Structure Weight = 417 g

Servo Weight = 55 g

Total Robot Weight = ______ g

## Load Distribution

### Formula

Load per Leg = Total Robot Weight / Number of Supporting Legs

### Result

Load per Leg = ______

## Torque Requirement

### Formula

Torque = Force × Distance

### Result

Required Torque = ______

## Torque Verification

Available Servo Torque = 11 kg·cm

Required Torque = ______

Safety Factor = Available Torque / Required Torque

Safety Factor = ______

## Motor Selection Verification

| Parameter | Value |
|------------|--------|
| Required Torque | ______ |
| Available Torque | 11 kg·cm |
| Safety Factor | ______ |
| Motor Status | Suitable / Not Suitable |

---

# Additional Mechanical Calculations

## Walking Force Calculation

### Required Inputs

- Total Robot Weight
- Crank Radius
- Linkage Dimensions
- Walking Speed

## Mechanical Efficiency Calculation

### Required Inputs

- Input Power
- Output Power

## Maximum Payload Capacity

### Required Inputs

- Available Torque
- Linkage Dimensions
- Robot Weight

## Battery Backup Calculation

### Required Inputs

- Battery Capacity (mAh)
- Average Current Consumption (A)

## Speed Analysis

### Required Inputs

- Servo RPM
- Crank Radius
- Step Length

## Stability Analysis

### Required Inputs

- Center of Gravity
- Leg Placement Coordinates
- Support Polygon Dimensions