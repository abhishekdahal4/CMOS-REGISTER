# CMOS Register File Design & DFF Physical Implementation

## Project Overview

This project explores the transistor-level design, performance characterization,
physical implementation, and functional verification of CMOS D flip-flops
and an 8×1-bit register file using Cadence Virtuoso and the SKY130
130 nm CMOS process.

Completed as part of the VLSI Design course at the University of Houston
in November 2026.

## Tools & Technologies

- Cadence Virtuoso
- Cadence Spectre
- Cadence Pegasus
- SKY130 PDK (130 nm CMOS)
- Transistor-level CMOS design
- Design Rule Checking (DRC)
- Layout Versus Schematic (LVS)
- Parasitic Extraction (PEX)
- Power, Performance, and Area (PPA) Analysis

## Project Architecture

The register file consists of:

- 8 CMOS D flip-flops
- 1 three-to-eight write decoder
- 8 write-feedback multiplexers
- 7 read-selection multiplexers
- Independent 3-bit read and write addresses
- Write-enable control logic

## D Flip-Flop Performance Comparison

Both architectures were evaluated at a 2 GHz clock frequency
and 1.8 V supply voltage.

| Parameter | Dynamic DFF | Feedback-Based DFF | Reduction |
|---|---:|---:|---:|
| Clock-to-Q Delay | 68.67 ps | 137.20 ps | 50.0% |
| Average Power | 36.27 µW | 112.47 µW | 67.7% |
| Transistor Channel Area | 0.858 µm² | 2.895 µm² | 70.4% |
| Transistor Count | 10 | 14 | 28.6% |

## Physical Implementation

The dynamic DFF was selected for physical implementation based
on its lower power consumption, delay, and transistor channel area.

| Parameter | Result |
|---|---:|
| Physical Layout Area | 48.199 µm² |
| Post-Layout Clock-to-Q Delay | 81.924 ps |
| Post-Layout Average Power | 51.104 µW |
| Clock Frequency | 2 GHz |
| Supply Voltage | 1.8 V |
| LVS Verification | Passed |
| DRC | Density-related findings remain |

## Register File Functional Verification

The complete register file schematic was successfully tested
at a 1 GHz clock frequency and 1.8 V supply voltage.

- Verified all eight register addresses
- Verified complementary data patterns
- Verified selective write operations
- Verified independent data retention
- Verified dynamic read selection
- Verified successive read and write operations

An initial 2 GHz register file simulation revealed data retention
issues. Reducing the clock frequency to 1 GHz restored correct
operation under the tested conditions.

## Project Report

[View the Complete Technical Report (PDF)](CMOS_Register_File_Design_Report.pdf)

## Future Development

- Physical layout of the 3-to-8 decoder
- Physical layout of the multiplexer network
- Complete register file physical implementation
- Full-system DRC and LVS verification
- Full-system parasitic extraction
- Register file post-layout performance characterization

## Author

Abhishek Dahal
Electrical Engineering
University of Houston
