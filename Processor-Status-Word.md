## Learning Outcome:
Design a PSW to capture status flags such as carry, zero, overflow, and sign.

***

## Tasks:
1. Define PSW bit-fields for a custom processor.
2. Simulate interactions between ALU and PSW.

***

## Description: 
The Processor Status Word (PSW) is a control and status register used in computer processors to store crucial information about the state of the processor. It contains flags and bits that represent conditions such as arithmetic overflow, zero results, carry operations, and interrupt enable/disable status. The PSW plays a vital role in managing the execution of instructions by maintaining context information, including the current privilege level, program counter, and condition codes. It helps in coordinating tasks like interrupt handling, mode switching, and error detection. By preserving the processor's state, the PSW allows seamless execution of processes, debugging, and recovery from errors, making it a key component in modern computing systems.