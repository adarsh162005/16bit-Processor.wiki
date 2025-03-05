## **Learning Outcome:**
Design and implement an ALU supporting 16-bit operations such as addition, subtraction, bitwise AND/OR, and shifts.

***

## **Tasks:**

1.   Design ALU components for basic arithmetic and logical operations.

2.   Simulate the design using a Simulation Tool.

3.   Test ALU for different bit widths (16-bit) and various operations.

***

## **Description:**

![1](https://github.com/user-attachments/assets/24e992b7-0f91-4b2e-a67e-587fdde28041)


An Arithmetic Logic Unit (ALU) is a fundamental component of a computer's CPU that performs arithmetic and logical operations. It handles operations like addition, subtraction, multiplication, division, and logical functions such as AND, OR, NOT. The ALU also performs bitwise operations and shifting/rotating of binary data. It operates based on opcodes to select the desired operation. The result of the ALU's operation is used in computations, decision-making, and data processing within the CPU.

***

## **Reference Images:**

![2](https://github.com/user-attachments/assets/1ce2545c-41a0-474f-8aa7-cb465c7bd641)

***

## **Working:**

### **1. Input:** 
Two 16-bit inputs labeled A and B are provided. 

***

### **2. Functional Unit:**

                                                                Arithmetic Operations:

**ADD:** Adds A and B.

**SUB:** Subtracts B from A.

**MUL:** Multiplies A and B.

**DIV:** Divides A by B, producing both a quotient and a remainder.

                                                                Data Manipulation Operations:

**EXCHANGE:** Performs swapping of two values.

                                                                Logical Operations:

**AND:** Performs a bitwise AND between A and B.

**OR:** Performs a bitwise OR between A and B.

**NOT:** Performs a reverse operation of truth value of either A or B.

                                                                Bitwise Shift/Rotation Operations:

**SHL (Shift Left):** Shifts the bits of A left by one or more positions.

**SHR (Shift Right):** Shifts the bits of A right by one or more positions.

**ROL (Rotate Left):** Rotates the bits of A to the left.

**ROR (Rotate Right):** Rotates the bits of A to the right.

***

### **3. Opcode Selector:**
The opcode is a 4-bit value that selects which operation the ALU should perform. Each opcode corresponds to one functional unit 

***

### **4.Multiplexer:**
The multiplexer selects the output of one functional unit based on the opcode value. 

If the opcode is **0000**, the **LOAD** operation result is selected 

If the opcode is **0001**, the **STORE** operation result is selected 

If the opcode is **0010**, the **ADD** operation result is selected 

If the opcode is **0011**, the **SUB** operation result is selected 

If the opcode is **0100**, the **MUL** operation result is selected 

If the opcode is **0101**, the **DIV** operation result is selected 

If the opcode is **0110**, the **INCREMENT** operation result is selected 

If the opcode is **0111**, the **DECREMENT** operation result is selected 

If the opcode is **1000**, the **AND** operation result is selected 

If the opcode is **1001**, the **OR** operation result is selected 

If the opcode is **1010**, the **NOT** operation result is selected 

If the opcode is **1011**, the **EXCHANGE** operation result is selected

If the opcode is **1100**, the **SHR** operation result is selected

If the opcode is **1101**, the **SHL** operation result is selected

If the opcode is **1110**, the **ROR** operation result is selected

If the opcode is **1111**, the **ROL** operation result is selected 

***

### **5.Output Selection:**
The output of the selected operation is displayed. 