# Nand2Tetris-I Capstone Project

**Name:** Rishabh Bhardwaj  
**Roll Number:** 2501730355

## Personal Configuration

- Personal Number: K = 55
- K mod 3 = 1
- K mod 4 = 3
- Box width: 16 × 4 = 64 pixels
- Box starting screen row: 15
- Box height: 20 rows

## Project Files

- `CPU.hdl` – Hack CPU implementation.
- `Memory.hdl` – Memory integration.
- `Computer.hdl` – Complete Hack computer integration.
- `assembler.py` – Two-pass Hack assembler.
- `Box.asm` – Keyboard-controlled 64 × 20 pixel box.
- `Box.hack` – Generated machine code.

## Assemble

Run the following command from the project folder:

```bash
python assembler.py Box.asm
```

This generates `Box.hack`.

## Verify

1. Open the Nand2Tetris Hardware Simulator.
2. Run the official CPU, Memory and Computer test scripts.
3. Open the CPU Emulator.
4. Load `Box.hack`.
5. Run the program.
6. Press and release keyboard keys to test box movement.
7. Verify that the box appears at screen row 15 with a height of 20 rows and width of 64 pixels.

**Note:** All simulator tests must actually be executed before reporting successful results.
