## Learning Outcome:
Implement a memory block (RAM/ROM) to store instructions or data for the processor.

***

## Tasks:
1. Design and simulate read/write operations for a 16x8 or 32x8 memory block.
2. Explore addressing mechanisms (immediate, direct, register, indirect).

***

## Description:

![3](https://github.com/user-attachments/assets/403c2e97-3a36-4531-8188-df4e24cd8749)


A simplified representation of a RAM module includes key components for data interaction with the CPU. Data is transferred via n-bit Data In/Out lines, where 'n' signifies the data bus width. A Write/Read control line determines whether data is being written to or read from memory. The specific memory location is selected using m-bit Address lines, with 'm' determining the addressable memory space (2^m locations). In operation, the CPU provides data and an address; the RAM then either stores the data at the specified address (Write operation) or retrieves the data from that address (Read operation), providing fast, temporary storage for active processes.

***

## Reference Images:

![4](https://github.com/user-attachments/assets/516c2c71-5e4c-4986-a624-ad6977e80051)