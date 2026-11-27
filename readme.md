# Assembly Lab

An interactive visual course and live CPU simulator for learning **Computer Architecture** and **Assembly Language**—watching how instructions like `MOV`, `LOAD`, `STORE`, `ADD`, `SUB`, `CMP`, `JMP`, `JNZ`, `PUSH`, and `POP` actually move data and signals inside the hardware.

## Features

- **Dual Interactive Architecture Views (`3D` & `2D 8086`)**: Toggle seamlessly between a looping **2.5D Isometric 3D** CPU workbench and a live animated **2D 8086 Microprocessor (BIU + EU)** block diagram with hollow bus channels, `Σ` address adder, `CS/SS/DS/ES/IP`, 6-byte pre-fetch queue, Control Unit, `AX–DX` registers, and notched ALU.
- **Step-by-Step Visual Curriculum**: 9 bite-sized lessons across 4 progressive chapters—*CPU Foundations*, *Arithmetic & Logic*, *Control Flow & Stack*, and *Writing Real Assembly*—with live telemetry (`PC`, `IR`, `Bus`, `FLAGS`, `Cycles`), interactive sliders, and synced assembly highlighting.
- **Code Lab (Live Assembly Simulator)**: Write and step through your own assembly programs (`MOV`, `LOAD`, `STORE`, `ADD`, `SUB`, `CMP`, `JMP`, `JZ`, `JNZ`, `PUSH`, `POP`, `HLT`, plus labels) with 4 built-in starter challenges.
- **Practice & Cheatsheet**: Predict-the-hardware-state quizzes and a scannable ISA quick-reference guide.
- **Keyboard-First Navigation**: Retractable Course Tree (`[`), quick command search (`Ctrl+K`), step controls (`←` / `→`), play/pause (`Space`), and replay (`R`).

## Curriculum

1. **CPU Foundations** — *How MOV Works*, *Fetch-Decode-Execute Cycle*, *Registers & Memory (LOAD / STORE)*
2. **Arithmetic & Logic** — *ADD, SUB & the ALU*, *CMP & CPU Flags*, *Bitwise Ops & Shifts*
3. **Control Flow & Stack** — *Jumps & Loops (JMP / JNZ)*, *The Stack (PUSH / POP)*
4. **Writing Real Assembly** — *How to Write Assembly Step-by-Step* + *Code Lab*

## Run Locally

No build tools or dependencies required—everything runs in a single self-contained HTML file:

1. Clone or download this repository.
2. Open `index.html` directly in any modern browser.

## Deploy on Vercel

1. Import this repository in Vercel.
2. Keep **Framework Preset** set to **Other** (no build command needed).
3. Click **Deploy**.

## License

MIT
