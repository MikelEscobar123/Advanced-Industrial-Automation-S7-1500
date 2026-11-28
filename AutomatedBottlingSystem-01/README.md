# Automated Bottling System

## Project Overview

Design and implementation of an automated bottle filling 
and transportation system using a Siemens S7-1500 PLC 
and TIA Portal V20.

The system manages two conveyor belts, filling valves, 
position sensors and tank level monitoring through 
sequential control.

## Technologies

- Siemens S7-1500 PLC
- TIA Portal V20
- S7-GRAPH
- Ladder Logic (LAD)
- GRAFCET
- Function Blocks (FB) and Data Blocks (DB)

## Operating Modes

| Mode | Description |
| --- | --- |
| Semi-automatic | Executes a single production cycle. |
| Automatic | Repeats production cycles until a stop is requested. |
| Automatic with drainage | Continues operation until the tank is empty. |

## Operating Sequence

1. Initialize motors and valves.
2. Transport the bottle to position P1.
3. Fill the bottle for 3 seconds.
4. Transport the bottle to position P2.
5. Activate the second conveyor belt.
6. Transport the bottle to position P3.
7. Wait for 2 seconds and remove the bottle.
8. Continue according to the selected operating mode.

## Emergency Handling

A dedicated emergency sequence manages the interruption 
of normal operation, tank drainage, bottle removal 
and system reset.

This logic is implemented for educational purposes and 
is not a certified industrial safety system.

## Software Architecture

The PLC program is divided into three main sequences:

- Command sequence.
- Operating sequence.
- Emergency sequence.

Each sequence is implemented using S7-GRAPH and 
integrated into the main program using LAD.

## Technical Skills

- Sequential industrial process control.
- Modular PLC programming.
- Sensor and actuator management.
- Timer and edge detection logic.
- Operating mode selection.
- Emergency handling and system reset.

## Requirements

- Siemens TIA Portal V20.
- STEP 7 Professional with S7-GRAPH support.

## Author

Mikel Escobar Díaz  
Industrial Electronics and Automation Engineering  
University of Deusto — 2026
