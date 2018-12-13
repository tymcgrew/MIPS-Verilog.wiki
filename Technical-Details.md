Our processor is a 32-bit MIPS RISC system, implemented on an Altera Cyclone IV FPGA and written in Verilog HDL using Quartus 16.1. All instructions and data are 4 bytes (1 word). The processor follows the typical 4-stage cycle of fetch, decode, execute, and writeback. Once a machine-code program is initialized into memory and the reset switch is flipped, the processor will run the program. For some programs, the user will input 16-bit signed integer arguments using switches and a button. The processor will always finish by displaying an output that is printed on eight 7-segment displays in signed base-ten format, allowing the display of any integer from -9,999,999 to 9,999,999.

For the processor to commence operations, the machine code program must be initialized into the on-chip Memory using a memory initialization file (.mif). This file contains the initial binary values for each line in the Memory. 

For an instruction to be executed by the processor, it must first be read out of the memory. The Program Counter (PC) designates the address within the memory that contains the desired word (32-bit line) to be read. Once an instruction has been properly fetched, the instruction is stored in the Instruction Register where it is decoded by the Control Unit. The control unit then activates the appropriate signals and data pathways for that instruction to ensure that pertinent data is passed to the appropriate locations (E.g. from register to register, from memory to register, from register to memory, etc.). For instructions relating to arithmetic and bitwise operations, the control unit will pass relevant data from the register through the ALU and the result back to the register. Once an instruction has been executed, the control unit updates the program counter’s stored address in one of three way:
1. Updating the PC to an encoded value (Jump)
2. Updating the PC by adding an amount (Branch)
3. Incrementing the PC by one (Default)

&nbsp;

**Finite State Machine for the Control Unit**

Writing this FSM in Verilog was made much quicker by using the [Verilog FSM tool](https://github.com/tymcgrew/Quartus_Verilog_Builder_v2)
![Control Unit FSM](https://github.com/tymcgrew/MIPS-Verilog/blob/master/Processor-MIPS-32bit/Control%20FSM.png)

&nbsp;


Our processor implements a significant portion of the MIPS ISA, however there are some key differences:
* Memory is word/line addressable, instead of byte addressable
* Memory size is 32 bits x 256 (2^8) lines, as opposed to the standard 32 bits x 1,073,741,824 (2^32 /4) lines 
* Floating point values, strings, and characters are not supported
* There is no pipe-lining- all instructions are executed sequentially with no optimization
* Shifting is not supported and the special registers hi and lo are not implemented