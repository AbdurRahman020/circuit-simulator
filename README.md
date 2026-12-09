# Circuit Simulator

A circuit simulator that runs in your browser. Draw a circuit, press **Run**, and see every node voltage and branch current.

**Live demo: https://AbdurRahman020.github.io/circuit-simulator/**
Offline: download `index.html` and open it in any browser.

## Quick start
1. Open the live demo.
2. **Circuit library** → **1. Series (12 V, 1k + 1k)**.
3. Read the node voltages and branch currents in the tables. It should show 6 mA.
4. Click a resistor, type a new value (`4.7k`), and watch the numbers change.
5. Check the answers by hand.

## Controls
| Action | How |
|---|---|
| Place a part | Pick it in the left toolbar, click the grid |
| Wire | **Wire** tool, click start then end |
| Move | Drag a part or a wire; connections stay attached |
| Move the whole circuit | **Ctrl+A**, then drag any part |
| Move a scope probe | Drag the CH1 / CH2 marker |
| Rotate / Delete / Undo | Select, then **R** / **Del**; **Ctrl+Z** to undo |
| Change a value | Click the part, edit it under Properties |
| Pan / zoom | Drag background / mouse wheel |

Values accept `k M m u n p`, e.g. `4.7k`, `100n`. Every circuit needs a **Ground** (0 V).

## Terms you should know
- **Node:** a point where parts connect. **Node voltage:** its voltage relative to ground.
- **Branch current:** the current through one part.
- **Nodal analysis:** write KCL at each node and solve **G·V = I** for the node voltages (G = conductance matrix, V = node voltages, I = source currents).
- **KCL / KVL:** currents at a node sum to zero; voltages around a loop sum to zero.
- **Floating node:** a node with no path to ground. **Short:** a source with a zero-resistance path across it. The simulator reports both.

## Lab experiments and where to try them
Work out the answer by hand first, then compare.

| Lab topic | Try this in the library |
|---|---|
| Ohm's law, power | 1. Series, 10. Source with internal resistance (power table) |
| Series and parallel Req | 1. Series, 2. Parallel, 3. Series-parallel, 8. Two-stage ladder |
| KVL, KCL | 1–3, 8 |
| Voltage and current division | 3. Series-parallel, 6. Current source |
| Nodal and mesh, two sources | 5. Two sources, 7. Voltage + current source, 4. Wheatstone bridge |
| Thevenin | Build the circuit, then its Thevenin equivalent, and compare the load |
| Superposition | Set one source to 0 V, solve, repeat, add the results |
| Maximum power transfer | 10. Change the load and watch the power |
| Oscilloscope, function generator | Function generator & scope group |
| Op-amp follower, inverting, non-inverting | O1, O2, O3 |
| Summer, subtractor | O4, O5, O6 |

**Error cases** group: circuits that are deliberately wrong (no ground, floating node, shorted source, ...). Find the mistake before reading the message.

## Beyond the basics
Capacitors, inductors, AC, diodes, transistors, comparators and a differential-equation circuit are also in the library. You don't need them for the semester project.

## For the semester project
The project is a DC circuit simulator you build yourself. Use Claude Code, Codex, Cursor or any other GenAI tool.

- This repo is a **reference**: build the same circuit in yours and compare numbers.
- **Test your solver:** 12 V with two 1 kΩ resistors in series must give 6 mA.
- **Hand-check every circuit** you demo. The report needs ten.
- Keep `PROMPTS.md` up to date: every prompt, and whether it worked. It is graded.
- Ask your AI for one feature at a time, and check every claim it makes by hand.
- **Viva:** you explain the values your simulator shows: why a node has that voltage, why a branch has that current, how G·V = I produces them, and what changes when you change a resistor or flip the switch. Pick any circuit you demoed and solve it by hand.
- Build your own with your own prompts. Don't submit this as yours.

## Notes
- Runs entirely in your browser; nothing is uploaded.
- Diode and transistor models are simple textbook ones, for coursework.
- Found a bug? Open an **Issue** with the circuit and what you expected.
