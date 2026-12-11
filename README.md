# Full Design System — Verilog RTL IP Collection

## About

A collection of digital-design building blocks and integration modules implemented in Verilog. The repository brings together common datapath, control, timing, clock-domain-crossing, and communication components, including an ALU, asynchronous FIFO, clock divider and mux, clock gating, data/reset synchronizers, pulse generator, register file, system controller, and UART-related logic.

The project is organized as reusable RTL blocks alongside top-level system integration and a ModelSim/QuestaSim simulation setup.

## Main design blocks

- **Datapath:** ALU and register file.
- **Clocking and CDC:** clock divider, clock divider/mux, clock gating, data synchronizer, reset synchronizer, pulse generator, and asynchronous FIFO.
- **Control and communication:** system-control logic and UART.
- **Integration:** top-level design and supporting backend logic.

## Simulation files

- `filelist.f` — RTL and testbench source list.
- `run.do` — ModelSim/QuestaSim compile, elaborate, and run script.
- `wave.do` — waveform configuration.

Run the simulation from the repository root in ModelSim or QuestaSim:

```tcl
do run.do
```

Review the individual module directories for each block's RTL implementation and supporting files.
