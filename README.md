# cpu_wb_cla_adder
HIGH SPEED, LOW POWER 32X32 BIT MULTIPLIER USING CARRY LOOK AHEAD ADDER
# High-Speed 32×32 Bit Multiplier Using Carry Look-Ahead Adder

## Overview
This project implements a high-speed 32×32-bit multiplier using Carry Look-Ahead Adders (CLAs) to improve performance and reduce critical path delay.  
The design is described at the Register Transfer Level (RTL) using Verilog, synthesized into a gate-level netlist, and verified through simulation and Automatic Test Pattern Generation (ATPG).

The multiplier uses CLA structures to enable parallel carry computation, significantly improving arithmetic speed compared to ripple-carry approaches.

---

## Key Features
- 32×32-bit multiplier architecture
- Carry Look-Ahead Adder based partial product addition
- RTL design in Verilog
- Pre-synthesis and post-synthesis verification
- Synthesis using Synopsys Design Compiler
- ATPG using Synopsys TetraMAX
- Area, power, and timing analysis

---

## Design Methodology
The project follows a standard digital design flow:

1. RTL design using Verilog
2. Pre-synthesis functional verification
3. Logic synthesis
4. Post-synthesis verification
5. Automatic Test Pattern Generation (ATPG)

This structured flow ensures correctness, performance optimization, and testability of the multiplier.

---

## Multiplier Architecture
The multiplier operates using the following steps:

1. Generate partial products from multiplicand and multiplier bits
2. Add partial products using Carry Look-Ahead Adders
3. Store the result in a 64-bit accumulator
4. Output the final product

This approach leverages the parallel carry computation of CLAs to reduce delay.

---

## Tools Used
- Verilog HDL – RTL design
- ModelSim – Simulation
- Synopsys Design Compiler – Synthesis
- Synopsys TetraMAX – ATPG and fault coverage

---

## Results Summary
Synthesis and analysis produced the following:

- Successful functional verification
- Gate-level netlist generation
- Area, power, and timing reports
- High test coverage using ATPG

Example results:
- Total cell area: ~6695 units
- Test coverage: ~99.58%

---


### ATPG (TetraMAX)
- Load gate-level netlist
- Apply fault model
- Generate test patterns

---

## Applications
- Digital signal processing
- Cryptography
- High-performance arithmetic units
- Embedded processors

Multipliers are core components in computational systems, and improving their efficiency directly enhances overall system performance.

---

## Future Work
- Integrate advanced Design-for-Test (DFT) techniques
- Add scan chains and BIST
- Optimize for lower power and area
- Compare with Wallace and Booth multipliers

---

## Author
Manasa Kunapareddy  
California State University, Fresno  
ECE-242: Digital Systems Testing and Testability

---

## License
This project is intended for academic and educational use.
