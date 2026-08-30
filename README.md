# VLIW Processor Architecture

This repository showcases the design and implementation of a custom **Very Long Instruction Word (VLIW)** processor operating on a single-cycle datapath. The architecture was engineered from the ground up to maximize Instruction-Level Parallelism (ILP), allowing multiple operations to be executed concurrently in a single clock cycle to optimize execution speed.

## 🧠 Architectural Overview

To achieve superscalar execution, the 32-bit instruction bus is fractionated concurrently into four independent 8-bit hardware lanes:
*   **Lane 1 (Memory & Data):** Manages RAM access (`ld`/`st`) and immediate value manipulation.
*   **Lane 2 (Control Logic):** Processes branch prediction and jump logic (`brzr`/`jr`).
*   **Lanes 3 & 4 (Arithmetic):** Independently control two separate Arithmetic Logic Units (ALUs) asynchronously.

## ⚙️ Core Engineering Achievements

### 1. Multi-Ported Register Bank (Solving Structural Hazards)
Standardizing parallel execution in a single cycle introduces severe structural hazards, especially with limited physical registers (R0 to R3). To overcome this, the register bank was heavily engineered into a central combinational routing hub:
*   **8 Independent Read Ports:** Enables all four execution lanes to fetch operands simultaneously without blocking.
*   **Write Arbitration Logic:** Implemented a strictly controlled Write Enable (WE) demultiplexing circuit. It utilizes equality comparators and AND/OR logic gates to arbitrate concurrent writebacks from Lanes 1, 3, and 4, preventing destructive data overlaps during the clock's rising edge.

### 2. Asynchronous Execution & Bypassing
*   **Hardware Bypassing (`R0_Forced`):** A dedicated multiplexer in the write-back stage intercepts memory operations. When immediate loading (`movh`/`movl`) is detected, it isolates the RAM and injects the value directly into the write line, saving crucial clock cycles.
*   **Decentralized Branch Logic:** Conditional jump validation (`CanJump`) is computed natively via an equality comparator linked to Lane 2, triggering instantaneous PC (Program Counter) multiplexing.

## 🛠️ Tech Stack
*   **Hardware Design & Simulation:** Logisim
*   **Architecture Paradigms:** VLIW, Superscalar Execution, Single-Cycle Datapath
*   **Low-Level Development:** Custom VLIW Assembly

> **Note:** This project was developed as part of advanced computer architecture studies to explore physical constraints in Instruction-Level Parallelism, hazard mitigation, and custom data routing.
