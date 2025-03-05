## 1. Program Counter Initialization

**Action:** The Program Counter (PC) is initialized with the starting address of the program, typically stored in ROM.

**Purpose:** The PC points to the address of the next instruction to be executed by the processor.

***


## 2. Instruction Fetch

**Steps:**

**PC → MAR:** The PC sends the address of the current instruction to the Memory Address Register (MAR).

**Memory → MBR:** The instruction is fetched from memory into the Memory Buffer Register (MBR).

**MBR → IR:** The fetched instruction is transferred to the Instruction Register (IR) for decoding.


***

## 3. Instruction Decode

**Action:** The Decode Unit analyzes the instruction stored in the IR.

**Details:**

**Opcode:** Specifies the operation (e.g., ADD, MOV).

**Operand:** Contains an immediate value directly encoded in the instruction.

                                    No register or memory addressing is needed for the operand, as it is part of the instruction itself.

***


## 4. Immediate Addressing

**Action:** Immediate addressing retrieves the operand directly from the instruction field.

**No Memory Access:** The operand value is readily available without accessing memory.

**Direct Data Use:** The immediate value is sent to the ALU or other processing unit for execution.

***


## 5. Operand Fetch

**Action:**

The operand value (immediate constant) is directly fetched from the instruction.

**Example:** For an instruction ADD R1, #20, the operand 20 is encoded in the instruction itself.

***


## 6. Execution

**Action:** The operation specified by the Opcode is executed using the immediate value.

**Arithmetic/Logical Operations:** Performed by the ALU (e.g., add the immediate value to a register).

**Example:** For ADD R1, #20, the ALU adds 20 to the current value of register R1.

***


## 7. Write Back

**Action:** The result of the execution is written back to the destination:

**Register Write:** Results of the operation are written to the destination register specified in the instruction (e.g., R1).

**No Memory Write:** Since the operand is immediate, there is typically no need for memory operations.

***

## Types of Micro-Operations:

### 1. Register Transfer

In immediate addressing, data is transferred directly from the instruction to a register or the Arithmetic Logic Unit (ALU).

**Example:** MOV R1, #5

**Micro-operation:** R1 ← 5

**Description:** The constant 5 is directly moved to register R1 without involving memory.

***


### 2. Arithmetic Operations

Immediate values are used directly in arithmetic computations.

**Example:** ADD R1, #10

**Micro-operations:**

**TEMP ← 10** (Fetch immediate value from the instruction).

**R1 ← R1 + TEMP** (Add immediate value to R1).

**Description:** The constant 10 is added to the current value of R1, and the result is stored back in R1.

***


### 3. Logical Operations

Immediate values are also used in logical operations like AND, OR, XOR.

**Example:** AND R2, #0F

**Micro-operations:**

**TEMP ← 0F** (Fetch immediate value from the instruction).

**R2 ← R2 AND TEMP** (Perform bitwise AND).

**Description:** The constant 0F (hexadecimal) is logically ANDed with the value in R2, and the result is stored back in R2.

***


### 4. Shift Operations

Immediate addressing can specify shift amounts directly in the instruction.

**Example:** LSHIFT R3, #2 (Logical shift left by 2 bits).

**Micro-operations:**

**TEMP ← 2** (Fetch immediate shift amount).

**R3 ← R3 << TEMP** (Shift R3 left by 2 bits).

**Description:** The value in R3 is shifted left by 2 positions, and the result is stored back in R3.

***


### 5. Control Operations

Immediate addressing is not typically used for control operations, but certain instructions (like incrementing the PC by an immediate value) can utilize it.

**Example:** ADD PC, #4

**Micro-operations:**

**TEMP ← 4** (Fetch immediate value from the instruction).

**PC ← PC + TEMP** (Increment the program counter by 4).

**Description:** The PC is incremented by the constant 4, skipping ahead by two instructions (assuming each instruction is 2 bytes wide)