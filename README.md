# Password-Locked-System
# 4-Bit Digital Password Security System

## Project Overview
This project is a digital password-protected safe system designed using digital logic circuits. It uses a 4-bit password mechanism to control access to the safe.

The system includes a numerical keypad that allows the user to enter numbers from 1 to 9. Each pressed key is represented by a 4-bit binary output.

## Key Features
- **4-Bit Password System:** Uses a 4-bit binary password for access control.
- **Numerical Keypad:** Allows password entry using buttons representing numbers from 1 to 9.
- **Seven-Segment Displays:** Used multiple times throughout the project to verify and display the entered numbers and ensure correct binary representation.
- **Digital Logic Design:** Implements password storage, comparison, and control using digital logic circuits.
- **Access Control:** Checks the entered password against the predefined password to determine whether access should be granted.

## Integrated Circuits Used
- CD4013
- CD4043
- CD4072
- CD4555
- 7400
- 7404
- 7432
- 7447
- 7474
- 7485
- 74194

## Main Components
- Push Buttons
- Seven-Segment Displays
- LEDs
- Resistors
- Diodes
## Project Overviwe

<img width="721" height="531" alt="image" src="https://github.com/user-attachments/assets/1eb2a5a4-af57-48a5-bb2e-fcff7f169d70" />

## Project Objective
The main objective is to apply digital electronics concepts in designing a practical security system, combining binary encoding, data storage, logic operations, and password verification into a single digital circuit.
A D Flip-Flop stores one bit of data. It transfers the value of D to Q at every Rising Edge of the clock signal (0 → 1).
Toggle Mode: When D is connected to Q̅, the output changes its state (0 to 1 or 1 to 0) at every rising clock edge.
When two D Flip-Flops are connected in cascade, they form a 2-bit Ripple Counter, where each stage divides the input frequency by 2.

SR Latch (Set-Reset Latch 4043IC):
An SR Latch is a basic memory circuit that stores one bit (0 or 1).
•	Set (S): Sets the output Q to HIGH (1).
•	Reset (R): Sets the output Q to LOW (0).
•	Hold (S=0, R=0): Keeps the previous output state.
•	Enable (E): Controls whether the stored state appears at the output.
