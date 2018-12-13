Welcome to the MIPS-Verilog wiki!

The aim of this project was to design and develop a processor based off of a subset of the MIPS Instruction Set Architecture (ISA). The hardware was designed in Verilog HDL for an Altera Cyclone IV field-programmable gate array (FPGA). We created the processor with the goal of having a general purpose computer processor that can execute sequential instructions and that a user can interact with.

At their most basic level, computer processors work by running sets of instructions (programs) that are kept on memory. These instructions can be split into different categories- arithmetic and logical, data transfer, sequencing, and system-call instructions. For examples, an arithmetic operation would be to add two numbers, a data transfer function would be to store a number in memory, a sequencing operation would be to skip the next instruction if a certain condition is met, and a system-call instruction would be to display an value. With enough of these basic instructions, the processor is capable of running just about any program that you can create.

These instructions can't be different for every processor, which is why there needs to be some standardization in the form of instruction set architectures- An ISA is an abstract model of a computer which allows for different implementations of itself, but which maintains compatibility across these different implementations. For our processor, we used the MIPS ISA, which is a RISC type ISA, meaning the instructions set is small and relatively simple, and as opposed to the CISC type of ISA. 

The full MIPS instruction set can be found [here](http://www.mrc.uidaho.edu/mrc/people/jff/digital/MIPSir.html). For our processor, we implemented a subset of these instructions, focusing on signed-integer operations and the more commonly used instructions. The set of instructions that we used and their details can be found on the "Instruction Set" page.

To make the processor do stuff, you have to write programs and put those programs on the memory. These programs need to be in machine code (binary!), so instead of writing in binary, we wrote our programs in MIPS Assembly Language on the [MARS IDE](http://courses.missouristate.edu/KenVollmar/mars/) which features an Assembly to Machine code compiler.

The hardware for our processor consists of multiple components, namely the Arithmetic Logic Unit (ALU), the Memory, the General-Purpose Register, the Control Unit, the Instruction Register, and the Program Counter (also a register). Here is the full hardware design with the data and control paths shown:
![Hardware Diagram](https://github.com/tymcgrew/MIPS-Verilog/blob/master/Processor-MIPS-32bit/32BitMIPS.png)
* The ALU, as its name suggests, carries out arithmetic operations, logical instructions (OR, AND, NOT), and comparisons.
* The Memory in the MIPS ISA stores both the instructions (programs) and the data that is used in these programs.
* The General Purpose Register is a 32 bit x 32 line register, used for the storage of temporary data and variables.
* The Control Unit is the brain of the system, a finite-state machine which decodes instructions, sends the control signals needed for that instruction to be carried out, and updates the Program Counter.
* The Instruction Register is a special register which holds the current instruction which is to be carried out by the Control Unit.
* The Program Counter is another special register which holds the Memory address of the next instruction to be carried out by the Control Unit. 