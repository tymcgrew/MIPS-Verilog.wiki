Our project uses a subset of the MIPS instruction set, focused on integer operations and more commonly used instructions. All instructions in MIPS are 32-bits (a word) long and have specific binary encodings so the Control Unit knows what to do with them. Instructions come in three different forms, as seen here:
![Instruction Types](https://github.com/tymcgrew/MIPS-Verilog/blob/master/Processor-MIPS-32bit/MIPSInstructionTypes.png)

**Arithmetic and Logical Instructions**

Instruction| Description| Operation | Encoding
--- | --- | --- | ---
ADDIU | Adds a register and a sign-extended immediate value and stores the result in a register | $t = $s + imm; advance_pc (4); | 0010 01ss ssst tttt iiii iiii iiii iiii
ADDU | Adds two registers and stores the result in a register | $d = $s + $t; advance_pc (4); | 0000 00ss ssst tttt dddd d000 0010 0001
