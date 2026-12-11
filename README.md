# Automated hospital sterilization unit

Supervisory control design for a hospital steam sterilizer (autoclave) for
reusable surgical instruments. The design covers:

- PLC sequence logic as IEC 61131-3 Sequential Function Charts (SFC)
- interlocks, fault handling and the safe state
- sensors and actuators, I/O mapping and the PLC tag list
- HMI/SCADA functions
- OT cybersecurity measures

Project for the *Supervisory Control and Monitoring* course, MSc in Computer
Engineering, Cybersecurity and Artificial Intelligence, University of
Cagliari, A.Y. 2025/2026.

📄 **Full report:** [docs/Automated_Hospital_Sterilization_Unit.pdf](docs/Automated_Hospital_Sterilization_Unit.pdf)

## Process

A pre-vacuum steam sterilization cycle at a 134 °C setpoint with 4 minutes of
exposure. All pressures are gauge pressures:

Idle → loading, area check and door locking → **pre-vacuum and leak check**
(Pvac ≤ -0.80 bar g) → steam admission and heat-up → **sterilization exposure**
(T ≥ 134 °C and 2.0-2.3 bar g for 4 min) → exhaust and drain → drying →
cooling → **safe unlock** (chamber at atmospheric pressure, T ≤ 45 °C) → cycle
report

The operator closes the door by hand; the PLC locks it only when nobody is in
front of it, and unlocks it only once the chamber is at atmospheric pressure
and cool enough to handle the instruments. Steam can only be admitted with
these conditions all met:

- the door is closed and locked;
- the vacuum valve is confirmed closed;
- steam is available;
- there is no emergency stop, overpressure or overtemperature.

Process valves are monostable and normally closed, so a valve closes by itself
when its step is left. The door lock and the steam supply, which must outlast
a single step, are stored actions with a matching reset.

## Control architecture

```mermaid
flowchart TD
    F["Field level<br/>Pt100 temperature, vacuum and pressure transmitters,<br/>steam flowmeter, humidity, door, load, safety area"]
    IO["I/O modules<br/>24 VDC digital I/O, 4–20 mA HART analog inputs"]
    PLC["PLC: Siemens S7-1500<br/>SFC sequence, interlocks, alarms, safe state"]
    HMI["Local HMI<br/>start/stop/reset, phase status, manual mode"]
    SCADA["SCADA station<br/>trends, alarm archive, users, reports"]
    DB[("Cycle database<br/>audit trail")]
    F --> IO --> PLC
    PLC --> HMI
    PLC <-->|authorized commands| SCADA
    SCADA --> DB
```

The HMI never bypasses the PLC: every operator command is a request that the
PLC validates against the interlocks before executing it.

## Main SFC

Each macro-step runs its own SFC: loading, pre-vacuum, heating, exposure and
exhaust. A fault or emergency stop in any active step moves the sequence to
the fault step and then to the safe state:

- steam closed and heating disabled;
- chamber vented through the exhaust valve;
- door kept locked until the chamber is verified safe and the operator resets.

```mermaid
flowchart TD
    S0(["S0 Idle: R DoorLockCmd"]) -->|"T0: start, auto mode, no fault"| S1["S1 Initialization: new cycle record"]
    S1 -->|"T1: sensors valid, safety relay OK, no alarm"| S2["S2 Loading and door locking (SFC 1)"]
    S2 -->|"T2: L_Done"| S3["S3 Pre-vacuum and leak check (SFC 2)"]
    S3 -->|"T3: V_Done"| S4["S4 Steam admission and heat-up (SFC 3)"]
    S4 -->|"T4: H_Done"| S5["S5 Sterilization exposure (SFC 4)"]
    S5 -->|"T5: ST_Done"| S6["S6 Exhaust, drying, cooling, unlock (SFC 5)"]
    S6 -->|"T6: E_Done"| S7["S7 Completed: store report"]
    S7 -->|"T7: report saved"| S0
    S1 & S2 & S3 & S4 & S5 & S6 -.-> TF{{"TF: EStop OR CriticalFault"}}
    TF --> SF["SF Fault reaction: steam off, cycle invalid, alarm"]
    SF -->|"TSF: alarm acknowledged"| SS["SS Safe state: vent chamber, door kept locked"]
    SS -.->|"TR: reset AND chamber verified safe"| S0
```

## What the report contains

| Section | Content |
| --- | --- |
| SFC logic | Main SFC, fault branch and 5 macro-SFCs following IEC 61131-3. Every transition condition is written as a complete Boolean expression, and every stored action (S) has its reset (R) |
| Variable dictionary | Origin and meaning of every variable, parameter and completion flag, plus the output equation of every physical output |
| Field devices | Sensor and actuator selection with ranges, signals and rationale |
| PLC I/O | 22 DI, 6 AI, 12 DO, 2 AO, full tag list, S7-1500 configuration with ET 200SP HART analog modules |
| HMI/SCADA | Screens, cycle report fields, alarm handling |
| Safety | 20 alarms (A01–A20: 17 critical, 3 warnings) with trigger, safe action and reset condition; 9 safety rules; interlock equations |
| Cybersecurity | Network segmentation, role-based access, audit trail, setpoint protection in the PLC, remote access, backups, change management |

## Authors

- Davide Mastromatteo ([@Dadimaster](https://github.com/Dadimaster))
- Diego Carta ([@Die08](https://github.com/Die08))
