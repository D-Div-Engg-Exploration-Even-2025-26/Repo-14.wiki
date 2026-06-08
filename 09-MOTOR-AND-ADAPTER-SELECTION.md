# 9.1 Power Supply Calculation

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
| Adapter Current | 2 A |
| Adapter Power | 5 × 2 |


Adapter Power = 5 × 2

Adapter Power = 10 W

## Conclusion

The total power consumption of the spider robot is approximately **5.3 W**. Therefore, a **5V adapter with a current rating greater than 1.5A** is sufficient for reliable operation.

---

# 9.2 Motor Sizing Calculation

## Servo Motor Selection

The locomotion system of the eight-legged robot is driven using a single MG996R servo motor. The motor was selected based on the estimated robot weight and the torque required to actuate the leg mechanism.

### Servo Specifications

| Parameter | Value |
|------------|---------|
| Servo Model | MG996R |
| Operating Voltage | 4.8–7.2 V |
| Rated Torque @ 6 V | 11 kg·cm |
| Servo Weight | 55 g |

---

## Design Parameters

| Parameter | Symbol | Value |
|------------|---------|---------|
| Number of Legs | n | 8 |
| Number of Servos | N | 1 |
| Acrylic Thickness | t | 4 mm |
| Gear Thickness | tg | 6 mm |
| Acrylic Structure Weight | Wacrylic | 765 g |
| Servo Weight | Wservo | 55 g |
| Electronics and Hardware Weight | We | 115 g |

---

## Total Robot Weight

The total robot mass is calculated as:

$$
W = W_{acrylic} + W_{servo} + W_e
$$

Substituting the estimated values:

$$
W = 765 + 55 + 115
$$

$$
W = 935\ g
$$

$$
W = 0.935\ kg
$$

The corresponding weight force is:

$$
F = mg
$$

$$
F = 0.935 \times 9.81
$$

$$
F = 9.17\ N
$$

---

## Load Distribution

Assuming that all eight legs contribute equally to supporting the robot weight:

$$
F_{leg} = \frac{F}{n}
$$

$$
F_{leg} = \frac{9.17}{8}
$$

$$
F_{leg} = 1.15\ N
$$

---

## Crank Radius

Based on the CAD model, the crank radius is approximated as:

$$
r = 15\ mm
$$

$$
r = 0.015\ m
$$

---

## Required Torque

The torque required to move the leg mechanism is:

$$
T = F_{leg} \times r
$$

Substituting the calculated values:

$$
T = 1.15 \times 0.015
$$

$$
T = 0.0173\ N\cdot m
$$

Converting to kg·cm:

$$
1\ N\cdot m = 10.197\ kg\cdot cm
$$

$$
T = 0.0173 \times 10.197
$$

$$
T = 0.18\ kg\cdot cm
$$

---

## Factor of Safety

A factor of safety of 2 is applied to account for frictional losses, dynamic loading, and manufacturing tolerances.

$$
T_{design} = 2 \times T
$$

$$
T_{design} = 2 \times 0.18
$$

$$
T_{design} = 0.36\ kg\cdot cm
$$

---

## Torque Verification

Available motor torque:

$$
T_{available} = 11\ kg\cdot cm
$$

Required design torque:

$$
T_{required} = 0.36\ kg\cdot cm
$$

Safety factor:

$$
SF = \frac{T_{available}}{T_{required}}
$$

$$
SF = \frac{11}{0.36}
$$

$$
SF = 30.56
$$

---

## Results

| Parameter | Value |
|------------|---------|
| Total Robot Mass | 0.935 kg |
| Weight Force | 9.17 N |
| Load per Leg | 1.15 N |
| Crank Radius | 15 mm |
| Required Torque | 0.18 kg·cm |
| Design Torque | 0.36 kg·cm |
| Available Servo Torque | 11 kg·cm |
| Safety Factor | 30.56 |

---

## Conclusion

The estimated total mass of the robot is **0.935 kg**. The calculated design torque requirement is **0.36 kg·cm**, while the MG996R servo motor can provide up to **11 kg·cm** of torque at 6 V.

Since the available torque is significantly greater than the required torque, the MG996R servo motor is suitable for driving the eight-legged walking mechanism and provides a substantial safety margin for reliable operation.