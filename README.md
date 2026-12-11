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
exposure:

Idle → loading and area check → door closing and locking → **pre-vacuum**
(Pvac ≤ -0.80 bar g) → steam injection and heating → **sterilization hold**
(T ≥ 134 °C for 4 min) → exhaust and drain → drying → cooling → **safe unlock**
(P ≤ 0.10 bar g, T ≤ 60 °C) → cycle report

The door unlocks only once chamber pressure and temperature are below the
safe thresholds. Steam can only be admitted with these four conditions all
met:

- the door is closed and locked;
- the safety area is clear;
- the vacuum valve is confirmed closed;
- there is no emergency stop.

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

Each macro-step runs its own SFC: loading, pre-vacuum, heating, hold and
exhaust. A fault or emergency stop in any active step moves the sequence to
the fault step and then to the safe state:

- steam closed;
- heating disabled;
- door kept locked while the chamber is unsafe.

```mermaid
flowchart TD
    S0(["S0 Idle"]) -->|"T0: start, auto mode"| S1["S1 Initialization"]
    S1 -->|"T1: sensors valid, no blocking alarm"| S2["S2 Loading and door locking"]
    S2 -->|"T2: L_Done"| S3["S3 Pre-vacuum"]
    S3 -->|"T3: V_Done"| S4["S4 Steam injection and heating"]
    S4 -->|"T4: H_Done"| S5["S5 Sterilization hold"]
    S5 -->|"T5: ST_Done, cycle valid"| S6["S6 Exhaust, drying, cooling"]
    S6 -->|"T6: E_Done, safe unlock done"| S7["S7 Completed: store report"]
    S7 -->|"T7: report saved"| S0
    S1 & S2 & S3 & S4 & S5 & S6 -.-> TF{{"TF: fault or E-stop"}}
    TF --> SF["SF Fault: stop dangerous actuators, alarm"]
    SF --> SS["SS Safe state"]
    SS -.->|"TR: reset and verified safe"| S0
```

## What the report contains

| Section | Content |
| --- | --- |
| SFC logic | Main SFC and 5 macro-SFCs. Each transition is expanded with the signals required TRUE or FALSE and its analog or timer conditions |
| Variable dictionary | Meaning of every Boolean, internal flag and derived completion flag |
| Field devices | Sensor and actuator selection with ranges, signals and rationale |
| PLC I/O | 23 DI, 6 AI, 12 DO, 2 AO, full tag list, S7-1500 configuration with ET 200SP HART analog modules |
| HMI/SCADA | Screens, cycle report fields, alarm handling |
| Safety | 20 alarms (A01–A20) with trigger, safe action and reset condition; 9 safety rules |
| Cybersecurity | Network segmentation, role-based access, audit trail, setpoint protection in the PLC, remote access, backups, change management |

## Authors

- Davide Mastromatteo ([@Dadimaster](https://github.com/Dadimaster))
- Diego Carta ([@Die08](https://github.com/Die08))
