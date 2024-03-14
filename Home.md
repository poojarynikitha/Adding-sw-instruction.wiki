Welcome to the Adding-sw-instruction wiki!

### Adding "sw" instruction


<img width="700" alt="300" src="https://github.com/poojarynikitha/Adding-sw-instruction/assets/126642704/1e966b00-9229-4e23-a91c-148c718af8a1">


* **INS**-INSTRUCTION MEMORY(Single Port)
* **DM**-DATA MEMORY(Single Port)
* **ALU**-Arithmetic Logic Unit(for load and store instruction)
* **SX**-Sign Extension
* The **ALU** receives inputs from various sources, including the register file and immediate values from instructions.
* For address calculation, a multiplexer is used to select between the register file output (for R-class instructions) and the sign-extended immediate value from the instruction (for load/store instructions).
