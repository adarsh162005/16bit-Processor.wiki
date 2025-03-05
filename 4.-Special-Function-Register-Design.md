## Learning Outcome:
Design a register file to store processor states and special function registers for specific control operations.  

***

## Tasks:
1. Design and implement special function registers (SFRs) such as PC, IR, MAR, MDR
2. Explore context switching scenarios.

***

## Description:


   Special Function Register (SFR)
SFRs are specific memory locations in microcontrollers used to control and monitor hardware. They manage tasks like I/O, timers, interrupts, and serial communication, acting as interfaces to hardware.

**Program Counter (PC):** Holds the address of the next instruction.

**Instruction Register (IR):** Stores the instruction currently being executed.

**Memory Address Register (MAR):** Holds the address of memory to be accessed.

**Memory Buffer Register (MBR):** Temporarily holds data being read or written to memory.

These registers coordinate to fetch, decode, and execute instructions.

***

## Reference Images:

![7](https://github.com/user-attachments/assets/87639c94-a8ea-4174-8e5f-0e80d6573dbd)