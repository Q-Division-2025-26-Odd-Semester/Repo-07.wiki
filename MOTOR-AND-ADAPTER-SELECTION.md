# 11.1 MOTOR SELECTION
## Motor Selection & Torque Calculation – Actuator 1 (Servo Motor)

| Sl. No. | Part            | Length (cm) | Width (cm) | Thickness (cm) | Volume (cm³) | Material       | Density (g/cm³) | Mass (kg) | Force (N) | Force (kgf) | Radius (cm) | Torque (kg-cm) | F.O.S | Final Torque (kg-cm) |
|--------|-----------------|-------------|------------|----------------|--------------|----------------|------------------|-----------|-----------|------------|-------------|----------------|-------|----------------------|
| 1 | Dispensing Door | 6 | 4 | 0.3 | 7.2 | Acrylic | 1.18 | 0.0085 | 0.205 | 0.0209 | 2.5 | 0.0522 | 1.5 | **0.0784** |
| 2 | Ingredient Load | – | – | – | – | Food material | 1.0 | 0.0036 | – | – | – | – | – | – |
| 3 | Mount Plate | 5 | 5 | 0.3 | 7.5 | Acrylic | 1.18 | 0.0089 | – | – | – | – | – | – |

**Total Effective Load (Force in kgf): 0.0209**

### Why this Torque is Perfect for 4 Servo Motors:

The final torque required to operate the dispensing door is 0.0784 kg-cm, which is very small.

Even a basic micro servo motor provides ≥ 1.8 kg-cm torque, which is more than 20 times higher than the required torque.

Using 4 servo motors distributes the load evenly, reduces stress on individual motors, and ensures smooth, reliable, and precise operation.

The selected torque value already includes a Factor of Safety (1.5), accounting for friction, minor misalignment, and repeated operation.

Hence, the calculated torque is more than sufficient and safely justifies the use of four servo motors for the dispensing mechanism.

---

## Motor Selection & Torque Calculation – Actuator 2 (60 RPM DC Motor)

| Sl. No. | Part          | Length (cm) | Width (cm) | Thickness (cm) | Volume (cm³) | Material | Density (g/cm³) | Mass (kg) | Force (N) | Force (kgf) | Radius (cm) | Torque (kg-cm) | F.O.S | Final Torque (kg-cm) |
|--------|---------------|-------------|------------|----------------|--------------|----------|------------------|-----------|-----------|-------------|-------------|----------------|-------|----------------------|
| 1 | Mixing Drum   | 10 | 10 | 3 | 300 | Acrylic | 1.18 | 0.3540 | 3.63 | 0.3700 | 5 | 1.8502 | 2 | **3.7003** |
| 2 | Mixing Blades | 10 | 2 | 0.2 | 4 | Acrylic | 1.18 | 0.009 | – | – | – | – | – | – |
| 3 | Shaft         | 12 | 0.8 | 6 | 6.03 | Nylon | 1.14 | 0.0069 | – | – | – | – | – | – |

**Total Mass Acting on Motor Shaft = 0.3699 kg**

### Why This Torque is Suitable for a 60 RPM DC Motor

The final required torque after applying a Factor of Safety = 2 is 3.7003 kg-cm.

Mixing operation involves starting torque, friction, and varying load, which are accounted for using the higher FOS.

A 60 RPM DC metal gear motor typically provides ≥ 5 kg-cm torque, which is greater than the calculated requirement.

Operating the motor below its rated torque ensures smooth mixing, reduced heating, and longer motor life.

 Hence, the calculated torque safely justifies the use of a 60 RPM DC geared motor for the mixing mechanism.

----

# 11.2 ADAPTER SELECTION:

Separate power supplies were used for the servo motors and the DC motor to ensure stable operation and avoid voltage drop.

---

## Adapter Selection – Servo Motors (Actuator 1)

| Parameter | Value |
|---------|-------|
| Operating Voltage | 5 V DC |
| Number of Servos | 4 |
| Estimated Current per Servo | 0.6 A |
| Total Estimated Current | 2.4 A |
| Estimated Power Requirement | 12 W |

**Adapter Used:**  
- 5 V DC adapter capable of supplying the required current

**Justification:**  
The total current requirement of the servo motors is approximately 2.4 A. The selected 5 V adapter was capable of supplying this current, ensuring smooth operation without voltage drop or jitter.

---

## Adapter Selection – DC Motor (Actuator 2)

| Parameter | Value |
|---------|-------|
| Motor Type | DC Gear Motor (60 RPM) |
| Operating Voltage | 12 V DC |
| Estimated Operating Current | ~1 A |
| Estimated Power Requirement | ~12 W |

**Adapter Used:**  
- 12 V DC adapter capable of supplying the required current

**Justification:**  
The 12 V adapter was selected to meet the voltage and current requirements of the DC motor, providing sufficient power during starting and mixing conditions.

---

## Final Power Supply Summary

- Servo Motors: **5 V DC adapter**
- DC Motor: **12 V DC adapter**
