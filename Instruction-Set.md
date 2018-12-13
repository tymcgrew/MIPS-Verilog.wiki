Our project uses a subset of the MIPS instruction set, focused on integer operations and more commonly used instructions. All instructions in MIPS are 32-bits (a word) long and have specific binary encodings so the Control Unit knows what to do with them. Instructions come in three different forms, as seen here:
![Instruction Types](https://github.com/tymcgrew/MIPS-Verilog/blob/master/Processor-MIPS-32bit/MIPSInstructionTypes.png)


&nbsp;

Here is an overview of all the instructions implemented on our processor. All information comes from [this page.](http://www.mrc.uidaho.edu/mrc/people/jff/digital/MIPSir.html)

**Arithmetic and Logical Instructions**

*Note that unsigned refers to the specification of not throwing overflow errors. All integers are assumed to be signed in this processor

Instruction| Description| Operation | Encoding
--- | --- | --- | ---
ADDU - Add unsigned | Adds two registers and stores the result in a register | $d = $s + $t; advance_pc (4); | 0000 00ss ssst tttt dddd d000 0010 0001
ADDIU - Add unsigned immediate | Adds a register and a sign-extended immediate value and stores the result in a register | $t = $s + imm; advance_pc (4); | 0010 01ss ssst tttt iiii iiii iiii iiii
SUBU - Subtract immediate| Subtracts two registers and stores the result in a register | $d = $s - $t; advance_pc (4); | 0000 00ss ssst tttt dddd d000 0010 0011
AND - Bitwise and | Bitwise ands two registers and stores the result in a register | $d = $s & $t; advance_pc (4); | 0000 00ss ssst tttt dddd d000 0010 0100
ANDI - Bitwise and immediate| Bitwise ands a register and an immediate value and stores the result in a register | $t = $s & imm; advance_pc (4); | 0011 00ss ssst tttt iiii iiii iiii iiii
OR - Bitwise or | Bitwise logical ors two registers and stores the result in a register | $d = $s \| $t; advance_pc (4);  | 0000 00ss ssst tttt dddd d000 0010 0101
ORI - Bitwise or immediate | Bitwise ors a register and an immediate value and stores the result in a register | $t = $s \| imm; advance_pc (4); | 0011 01ss ssst tttt iiii iiii iiii iiii

&nbsp;

**Data Transfer Instructions**

Instruction| Description| Operation | Encoding
--- | --- | --- | ---
LW - Load word | A word is loaded into a register from the specified address. | $t = MEM[$s + offset]; advance_pc (4); | 1000 11ss ssst tttt iiii iiii iiii iiii
SW - Store word | The contents of $t is stored at the specified address. | MEM[$s + offset] = $t; advance_pc (4); | 1010 11ss ssst tttt iiii iiii iiii iiii

&nbsp;

**Sequencing Instructions**

Instruction| Description| Operation | Encoding
--- | --- | --- | ---
BEQ - Branch on equal | Branches if the two registers are equal | if $s == $t advance_pc (offset << 2)); else advance_pc (4); | 0001 00ss ssst tttt iiii iiii iiii iiii
BNE - Branch on not equal | Branches if the two registers are not equal | if $s != $t advance_pc (offset << 2)); else advance_pc (4); | 0001 01ss ssst tttt iiii iiii iiii iiii
J - Jump | Jumps to the calculated address | PC = nPC; nPC = (PC & 0xf0000000) \| (target << 2); | 0000 10ii iiii iiii iiii iiii iiii iiii
JR - Jump register | Jump to the address contained in register $s | PC = nPC; nPC = $s; | 0000 00ss sss0 0000 0000 0000 0000 1000
JAL - Jump and link | Jumps to the calculated address and stores the return address in $31 | $31 = PC + 8 (or nPC + 4); PC = nPC; nPC = (PC & 0xf0000000) \| (target << 2); | 0000 11ii iiii iiii iiii iiii iiii iiii
BLTZ - Branch on less than zero | Branches if the register is less than zero | if $s < 0 advance_pc (offset << 2)); else advance_pc (4); | 0000 01ss sss0 0000 iiii iiii iiii iiii
SLT - Set on less than (signed) | If $s is less than $t, $d is set to one. It gets zero otherwise. | if $s < $t $d = 1; advance_pc (4); else $d = 0; advance_pc (4); | 0000 00ss ssst tttt dddd d000 0010 1010

&nbsp;

The MIPS instruction set contains a special instruction called syscall, which reads arguments from the register and carries out functions. These functions are unique in that they vary depending on the system's peripherals. For example, displaying an integer would vary depending on which piece of hardware you are using for the display. Syscall information comes from [this page.](http://courses.missouristate.edu/kenvollmar/mars/help/syscallhelp.html)

**System Call Instructions**

Service| Code in $v0| Arguments| Result
--- | --- | --- | ---
print integer | 1 | $a0 = integer to print |
read integer | 5 | | $v0 contains integer read
exit (terminate execution) | 10 | | 
sleep | 32 | $a0 = the length of time to sleep in milliseconds | Causes the system to sleep for (at least) the specified number of milliseconds