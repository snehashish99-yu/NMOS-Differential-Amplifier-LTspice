# NMOS-Differential-Amplifier-LTspice
Design and transient simulation of an NMOS differential amplifier using LTspice, exploring MOSFET operation, biasing and differential signal amplification.
# NMOS Differential Amplifier Design and Simulation Using LTspice

## 1. Project Overview

This project focuses on the design and simulation of an NMOS Differential Amplifier using LTspice.

A differential amplifier is an important building block in analog integrated circuits. It amplifies the voltage difference between two input signals and is widely used in operational amplifiers, comparators and CMOS analog circuits.

The main objective of this project is to understand NMOS transistor operation, differential pair behaviour, current distribution and output voltage response through circuit simulation.

## 2. Project Objectives

- Understand the working principle of an NMOS differential pair.
- Study MOSFET biasing and transistor operation.
- Analyse current distribution between two NMOS transistors.
- Observe input and output voltage waveforms.
- Understand the fundamentals of analog and CMOS circuit design.

## 3. Circuit Components

| Component | Value |
|---|---|
| NMOS Transistors | 2 |
| Drain Resistors | 5 kΩ each |
| Supply Voltage | 3.3 V |
| Tail Current Source | 500 µA |
| Input Signal | 1 kHz Sine Wave |
| Simulation Tool | LTspice |

*Values are based on the current simulation schematic.*

## 4. Working Principle

The circuit consists of two NMOS transistors sharing a common tail-current source.

When the input voltage changes, the drain currents of the two transistors redistribute according to their gate voltages.

The drain resistors convert these current variations into output voltage variations.

This principle allows the circuit to respond to the difference between two input signals.

## 5. Simulation

The circuit was designed and simulated using LTspice.

Transient analysis was performed to observe the input and output voltage waveforms over time.

The simulation helps investigate:
- Input signal behaviour.
- Output voltage variations.
- MOSFET current distribution.
- Differential amplifier operation.

## 6. Applications

- Operational Amplifiers (Op-Amps)
- CMOS Analog Integrated Circuits
- Comparators
- Sensor Signal Conditioning
- Analog Signal Processing

## 7. Tools Used

- LTspice
- Analog Electronics
- MOSFET Circuit Design
- Circuit Simulation

## 8. Future Improvements

- DC Operating Point Analysis
- Differential Voltage Gain Calculation
- Common-Mode Gain Analysis
- CMRR Calculation
- CMOS Current Mirror Load Design
- Two-Stage CMOS Operational Amplifier Design

## 9. Learning Outcome

This project provided practical exposure to NMOS transistor circuits, differential amplifier architecture and analog circuit simulation.

It is an initial step towards understanding CMOS Analog IC Design and VLSI circuit development.

---

**Project Category:** Analog Electronics / CMOS Circuit Design

**Status:** Initial Design and Simulation

**Simulation Platform:** LTspice
