# high-speed-mac

# High-speed Multiplier-Based MAC for Neural-Network Accelerators

> Multiply–Accumulate (MAC) unit designed for high throughput and low latency — targeted as a building block for neural-network accelerators.  
> This repository contains Verilog RTL, testbenches, example simulation scripts and notes for synthesis/FPGA prototyping.

---

## Table of Contents
1. [Abstract](#abstract)  
2. [Highlights & Features](#highlights--features)  
3. [Architecture Overview](#architecture-overview)  
4. [Design Details](#design-details)  
5. [Verification & Simulation](#verification--simulation)  
6. [Synthesis & FPGA Prototyping](#synthesis--fpga-prototyping)  
7. [Reference / Expected Results (Illustrative)](#reference--expected-results-illustrative)  
8. [Repository Structure](#repository-structure)  
9. [How to Run (Quick Start)](#how-to-run-quick-start)  
10. [How to Cite / References](#how-to-cite--references)  
11. [License & Contact](#license--contact)

---

## Abstract
This project implements a high-performance MAC (Multiply–Accumulate) unit optimized for neural-network workloads. The MAC pairs a high-speed multiplier (Wallace-tree / Booth hybrid options) with a pipelined accumulator and optional activation support (e.g., ReLU).  
The design emphasizes a balance between throughput, latency, and area, and is organized to be synthesizable for FPGA prototyping and scalable for ASIC exploration.

---

## Highlights & Features
- Parameterizable bit-width (`WIDTH`) and pipeline depth (`PIPELINE_STAGES`)  
- High-speed multiplier options:
  - Wallace-tree reduction network
  - Booth encoding for reduced partial products  
- Pipelined datapath for high-frequency operation (target: 500+ MHz)  
- Accumulator with feedback and optional ReLU activation  
- Self-checking testbenches for verification  
- Synthesis scripts for FPGA and ASIC (example flow)  
- Clean modular RTL — reusable for NN accelerators and DSP pipelines

---

## Architecture Overview

