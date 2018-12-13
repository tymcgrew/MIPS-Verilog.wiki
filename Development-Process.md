We approached the implementation of the processor by first analyzing the MIPS ISA and familiarizing ourselves with the model, datapaths, and instruction set. The main resource for this was [this YouTube channel](https://www.youtube.com/channel/UC0j4jTCkhMLmGwriVbbBtSw). Once we had a solid grasp on these ideas, we began the design process by progressively developing each component of the processor, excluding the Control Unit:
* ALU
* Memory
* General-Purpose Register
* Instruction Register
* Program Counter

We constructed each component as an individual subsystem(project) in Verilog to preserve the modularity and debugging potential of the design. Once all components were designed and tested, we created an initial [hardware diagram](https://github.com/tymcgrew/MIPS-Verilog/blob/master/Processor-MIPS-32bit/32BitMIPS.png) with data paths and control signals. We also created a [finite state machine diagram](https://github.com/tymcgrew/MIPS-Verilog/blob/master/Processor-MIPS-32bit/Control%20FSM.png) for the Control Unit. Creating, analyzing, and updating these two diagrams was the most challenging part of the design process as they required the most conceptual and critical thinking. All of the hardware code came directly from these diagrams, and just needed to be translated into Verilog HDL.

For our first prototype, we designed the Control Unit to be able to carry out all the instructions needed for a simple addition program (add2). This program takes two 16-bit signed integers from the user, sign extends them to 32-bit integers, adds them, and displays the result back to the user. This prototype only used four instructions, but was significant because it used every component of the system and served as a valuable proof-of-concept.

From there, we developed our processor iteratively by:
1. Developing a new program that would use 1-3 new instructions
2. Verifying that no new hardware changes were needed, and making those changes if they were needed
3. Running the program on the processor and debugging if any problems arose

Once we had a satisfactory final product, we modified the output to display the numbers on the eight 7-segment displays in signed base-ten (decimal) form to make it easy for humans to read and interpret. Then we combined all of our components into one project and all of our programs into one location and put that finished product here on this repository.