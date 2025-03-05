## Learning Outcome:
Understand instruction formats for different addressing modes and implement an instruction lifecycle.

***

## Tasks:
1. Define instruction formats for immediate, direct, register, and indirect addressing.
2. Simulate instruction fetch-decode-execute-write back cycle.

***

## Description:
Instruction format and lifecycle are key concepts in computer architecture that determine how a processor executes instructions. The instruction format specifies how an instruction is encoded, including the opcode (which indicates the operation to be performed) and the operands (which are specified using various addressing modes such as immediate, direct, indirect, register, and indexed). The instruction lifecycle involves several stages: fetching the instruction from memory, decoding it to interpret the operation and operands, executing the operation using the specified operands, and writing back the result to the appropriate destination. Understanding these concepts is crucial for optimizing CPU performance, designing efficient hardware, and developing effective low-level software, as they ensure that instructions are executed correctly and efficiently within the processor 

***

### 1. Immediate Addressing Mode

**Definition:**
The operand is directly specified within the instruction itself, as a constant value.

**Format:**

**Opcode:** Specifies the operation to be performed.

**Immediate Data:** The constant operand value embedded in the instruction.

**Example:**
ADD R1, #5
Adds the immediate value 5 to the contents of register R1.

**Usage:**

Suitable for operations that involve constants, like adding a specific value to a register.


***

### 2. Register Addressing Mode

**Definition:**
The operand is located within a CPU register, and the register is specified in the instruction.

**Format:**

**Opcode:** Specifies the operation to be performed.

**Register:** Specifies the register that holds the operand.

**Example:**
MOV R1, R2
Moves the value from register R2 to register R1.

**Usage:**

Commonly used for operations that involve register-to-register data movement or computation.


***

### 3. Direct Addressing Mode

**Definition:**
The operand’s memory address is explicitly provided in the instruction.

**Format:**

**Opcode:** Specifies the operation to be performed.

**Memory Address:** Specifies the location in memory where the operand is stored.

**Example:**
LOAD R1, 1000
Loads the data from memory address 1000 into register R1.

**Usage:**

Typically used when accessing a specific memory location directly, such as loading or storing data.

***


### 4. Indirect Addressing Mode

**Definition:**
The instruction provides the address of a memory location, which then points to the actual operand.

**Format:**

**Opcode:** Specifies the operation to be performed.

**Address/Pointer:** Specifies a memory address that holds the effective address of the operand.

**Example:**
LOAD R1, (R2)
Loads the data from the memory location whose address is stored in register R2 into register R1.

**Usage:**

Useful when dealing with data whose address is dynamic or stored in memory, such as pointers.

***


## Summary of Addressing Modes:

**Immediate Addressing Mode:** Operand is a constant value within the instruction.

**Register Addressing Mode:** Operand is a register value.

**Direct Addressing Mode:** Operand is located at a specified memory address.

**Indirect Addressing Mode:** Operand's address is pointed to by a register or memory location.


***

## Reference Images:
 
![8](https://github.com/user-attachments/assets/49ceee42-255c-46a3-b56e-edb9ff36aea6)


***


## Working:

### Program Counter Initialization:

The PC (Program Counter) is initialized to point to the start of the program in the Code Memory (ROM). This is handled by the PC Initialise module.


### Instruction Fetch:

The PC sends the current instruction address to the MAR (Memory Address Register).

The Code Memory outputs the instruction at that address, which is temporarily stored in the MBR (Memory Buffer Register).

The instruction is transferred from the MBR to the IR (Instruction Register) for decoding.


### Instruction Decode:

The IR contains the fetched instruction.

The Decode Unit splits the instruction into:

**Opcode (OP):** Specifies the operation (e.g., LOAD, STORE, ADD).

**Operand:** Specifies the memory address or register to access.

In direct addressing mode, the operand directly specifies a memory address.


### Operand Fetch:

If the instruction requires data from memory:

The operand in the instruction (a memory address) is sent to the MAR.

A read signal (RW) is generated to fetch the data from the specified address in Data Memory (RAM).

The data is loaded into a temporary register .


### Execution:

Depending on the opcode, the processor performs the specified operation:

**LOAD:** Transfer data from memory to a register.

**STORE:** Write data from a register into memory.

**Arithmetic/Logical Operations:** Data from registers RA and RB is sent to the ALU, which performs the computation and stores the result in RZ.


### Write Back:

For certain instructions (e.g., STORE), the result in RZ is written back to memory. The MAR is set to the target address, and a write signal (RW) triggers the operation.

**Summary of the Workflow:**
Program Counter initializes to the starting address of the program.

Instruction Fetch retrieves the instruction from memory.

Instruction Decode identifies the operation (opcode) and the operand (immediate constant value).

Operand Fetch retrieves the immediate operand directly from the instruction (no memory access needed).

Execution performs the operation (e.g., arithmetic, logical) using the register and the immediate operand.

Write Back stores the result in the destination register.