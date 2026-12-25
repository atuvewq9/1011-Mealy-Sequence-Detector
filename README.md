# 1011 Mealy FSM Sequence Detector

## Overview

A serial sequence detector designed using Verilog HDL and a Mealy Finite State Machine (FSM). The circuit detects the binary sequence `1011` in a continuous serial input stream.

The design supports overlapping sequence detection.

## Design Specifications

- **FSM Type:** Mealy
- **Target Sequence:** 1011
- **Input:** Serial data (`din`)
- **Output:** Detection signal (`detected`)
- **Clock:** Positive-edge triggered
- **Reset:** Synchronous, active-high
- **Overlapping Detection:** Supported
- **HDL:** Verilog

## State Design

The FSM uses four states:

| State | Description |
|---|---|
| S0 | No matching bits detected |
| S1 | Detected `1` |
| S2 | Detected `10` |
| S3 | Detected `101` |

When the FSM is in S3 and receives input `1`, the sequence `1011` is detected and the output becomes HIGH.

## State Transitions

| Current State | Input 0 | Input 1 |
|---|---|---|
| S0 | S0 | S1 |
| S1 | S2 | S1 |
| S2 | S0 | S3 |
| S3 | S2 | S1 (Detection = 1) |

## Implementation

The design is divided into:
1. State register using a positive-edge-triggered sequential block.
2. Next-state logic using a combinational `always @(*)` block.
3. Mealy output logic based on current state and input.
4. A Verilog testbench for functional verification.

## Verification

The testbench applies the serial input sequence:

`1011011`

Expected detection events occur when the fourth and seventh input bits complete the pattern `1011`.

## Simulation Tools

- EDA Playground
- Icarus Verilog
- EPWave


## Key Concepts Demonstrated

- Finite State Machines (FSM)
- Mealy Machine Architecture
- Sequential RTL Design
- State Transition Logic
- Overlapping Sequence Detection
- Verilog Testbench Development
- Functional Simulation and Waveform Analysis


Aditi Srivastava  
B.Tech Electronics Engineering (VLSI Design)  
Banasthali Vidyapith
