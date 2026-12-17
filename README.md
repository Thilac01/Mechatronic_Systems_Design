# Industrial Motor Control & Safety Interlocks

**ME5020 — Mechatronic Systems Design | Week 03**  
University of Peradeniya

## Overview

An educational PLC programming project for motor start/stop control, emergency-stop interlocking, fault memory and machine-state indication using IEC 61131-3 Ladder Diagram (LD) and OpenPLC.

## Features

- Motor start/stop with latching memory.
- Stop priority over simultaneous Start commands.
- Emergency-stop override and persistent fault memory.
- Explicit fault reset after E-Stop release.
- Prevention of unintended restart following an emergency stop.
- Mutually exclusive three-lamp state indication.

## System Requirements

| Component | Purpose |
|---|---|
| OpenPLC Editor | Ladder logic development |
| OpenPLC Runtime v4 | PLC execution |
| ESP32 | Laboratory PLC substitute |
| Start, Stop and Fault Reset buttons | Operator commands |
| E-Stop button | Emergency override input |
| Three-lamp indicator tower | Machine-state indication |
| LED | Motor representation |

## System States

| State | Motor | Green | Yellow | Red |
|---|---|---|---|---|
| Idle | OFF | OFF | ON | OFF |
| Running | ON | ON | OFF | OFF |
| Fault | OFF | OFF | OFF | ON |

## Control Logic

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Running: Valid Start
    Running --> Idle: Stop
    Idle --> Fault: E-Stop
    Running --> Fault: E-Stop
    Fault --> Idle: E-Stop released and Fault Reset
```

Fault conditions take priority over all other commands. Stop takes priority over Start. Releasing the E-Stop alone must not clear the fault or restart the motor. A new Start command is required after reset.

## Getting Started

1. Install [OpenPLC Editor and Runtime](https://autonomylogic.com/).
2. Open the ladder logic project in OpenPLC Editor, if included in this repository.
3. Configure the digital input and output addresses to match the laboratory hardware.
4. Build and deploy the program to the configured runtime.
5. Verify the control logic using the motor-representing LED and indicator tower.

## Validation Checklist

| Test | Expected behaviour |
|---|---|
| Normal start/stop | Motor remains on after Start release; Stop returns system to idle |
| Heavy Hand | Simultaneous Start and Stop commands keep motor off |
| Panic | E-Stop overrides Start and activates fault indication |
| False Restart | E-Stop release does not clear the fault or restart the motor |
| State Isolation | Exactly one indicator lamp is active at a time |

These are acceptance criteria, not recorded test results.

## Reference

ME5020 — Mechatronic Systems Design, Week 03: PLC Programming, Section 3.4, Industrial Motor Control & Safety Interlocks.

## Safety Notice

This project is intended for educational demonstration using an LED to represent a motor. It is not a certified industrial safety system. Real machinery requires an independently engineered, safety-rated emergency-stop circuit and appropriate risk assessment.

## Author

Thilac R. — Department of Mechanical Engineering, University of Peradeniya.
