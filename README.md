# Password-Based-door-lock
Password-based Door Lock using Mealy FSM in Verilog with real-time sequence detection
# 🔐 Password-Based Door Lock (Mealy FSM)

## 📌 Overview
This project implements a digital password-based door locking system using a Mealy Finite State Machine (FSM) in Verilog HDL. The system validates a sequence of inputs as a password and grants access only when the correct sequence is entered.

## ⚙️ Features
- Mealy FSM based design
- Real-time password verification
- Immediate output response
- Reset functionality for incorrect attempts

## 🧠 Working Principle
The system transitions through different states based on user input.
- Correct sequence → Door Unlock
- Wrong input → Reset to initial state

## 🛠️ Tools Used
- Verilog HDL
- Cadence NCLaunch / Xilinx Vivado

## 📁 Files Included
- `design.v` → Main Verilog module
- `testbench.v` → Simulation testbench
- `waveform.png` → Output waveform

## ▶️ Simulation Result
The waveform verifies correct state transitions and output behavior for both valid and invalid password inputs.

## 🚀 Applications
- Digital security systems
- Electronic locks
- Access control systems
