# VLSI RTL Design and Verification Portfolio

Welcome to my VLSI RTL Design and Verification portfolio.

I am an Electronics and Communication Engineering student interested in **VLSI RTL design, RTL verification, digital electronics, embedded systems, automotive electronics, and hardware security**.

This repository contains hands-on Verilog RTL projects, testbenches, simulation workflows, and waveform-based verification exercises.

## About Me

I am currently pursuing a B.Tech in Electronics and Communication Engineering at Kalasalingam Academy of Research and Education (2023–2027).

My technical interests include:

- RTL design using Verilog
- Digital design and verification
- RTL-to-GDSII flow
- Embedded systems and sensor interfacing
- Automotive electronics
- Hardware security
- Testing, validation, and quality engineering

## Technical Skills

### VLSI and Hardware

- Verilog HDL
- RTL design
- RTL verification
- Digital electronics
- Combinational and sequential logic
- Finite state machines
- Arithmetic circuits
- RTL-to-GDSII flow
- Yosys
- OpenLane
- GTKWave
- Icarus Verilog

### Embedded Systems

- Microcontroller fundamentals
- Embedded systems basics
- Sensors and sensor interfacing
- GPS integration
- Real-time monitoring

### Programming and Tools

- Core Java
- Python basics
- MATLAB
- Git
- GitHub
- Object-oriented programming
- Basic data structures and algorithms

## Featured Project

### SURAKSHA-A — Ascon AEAD Cryptographic Core

**Tools:** Verilog, RTL-to-GDSII, Yosys, OpenLane, 180 nm PDK  
**Domain:** Hardware security, cryptographic hardware, secure edge IoT

- Co-developed a dual-mode Ascon AEAD cryptographic hardware core under the Chips-to-Startup (C2S) programme.
- Contributed to RTL design and verification of a rotational-diversity fault-detection scheme.
- Supported verification against 1,089 published Known Answer Test (KAT) vectors with zero failures.
- Participated in logic synthesis and an OpenLane RTL-to-GDSII tapeout dry run on a 180 nm PDK.
- Assisted in achieving clean DRC and LVS results and timing closure at 25 MHz.

## Other Projects

### Smart Emergency Alert System

**Tools:** Java, GPS, sensor integration  
**Domain:** Automotive safety, embedded systems

- Developed an accident-detection workflow using vehicle sensor inputs.
- Integrated GPS-based location sharing to notify emergency contacts during an accident.
- Designed the application workflow and alert logic.

### Intelligent Water Quality Monitoring System

**Tools:** Python, sensors, MATLAB  
**Domain:** Embedded systems, real-time monitoring

- Built a real-time monitoring system for pH, TDS, turbidity, and temperature.
- Processed live sensor readings and displayed water-quality parameters.
- Developed the sensor-interfacing and monitoring module.

### GeoFence Livestock Tracking System

**Tools:** GPS, Python, embedded logic  
**Domain:** GPS tracking, geofencing

- Designed a GPS-based tracking solution using virtual geofence boundaries.
- Implemented boundary-detection logic to generate alerts when a tracked subject moved outside the safe zone.

## RTL Learning Projects

This repository also includes Verilog RTL learning projects covering:

- Multiplexers, decoders, encoders, and priority encoders
- Adders, subtractors, ALUs, and arithmetic circuits
- Counters, shift registers, registers, and sequential logic
- Finite state machines and control logic
- FIFOs and memory structures
- Signed arithmetic, saturation, overflow, and multiply-accumulate units
- Testbench development and waveform verification

## Project Structure

Each RTL project is organized as:

```text
project_name/
├── rtl/
│   └── design.v
├── tb/
│   └── design_tb.v
└── sim/
    ├── design.vvp
    └── design.vcd
```

## How to Simulate

Example:

```powershell
cd project_name
iverilog -g2012 -o sim\design.vvp rtl\design.v tb\design_tb.v
vvp sim\design.vvp
gtkwave sim\design.vcd
```

## Contact

- GitHub:(https://github.com/sseshuthota-jpg/vlsi-rtl-portfolio/edit/main/README.md)
- LinkedIn: linkedin.com/in/naga-seshu-thota-62ba202b
- Email: sseshuthota@gmail.com

## License

This project is licensed under the MIT License.
