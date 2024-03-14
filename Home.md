Welcome to the Adding-sw-instruction wiki!

### Adding "sw" instruction


<img width="700" alt="300" src="https://github.com/poojarynikitha/Adding-sw-instruction/assets/126642704/1e966b00-9229-4e23-a91c-148c718af8a1">


* **INS**-INSTRUCTION MEMORY(Single Port)
* **DM**-DATA MEMORY(Single Port)
* **ALU**-Arithmetic Logic Unit(for load and store instruction)
* **SX**-Sign Extension
* The **ALU** receives inputs from various sources, including the register file and immediate values from instructions.
* For address calculation, a multiplexer is used to select between the register file output (for R-class instructions) and the sign-extended immediate value from the instruction (for load/store instructions).
*  Before passing the immediate value to the ALU for address calculation, it undergoes sign extension to ensure it's treated as a signed value, extending the sign bit to fill the 32-bit output.
* Multiplexers are used to select the appropriate input paths based on the instruction type. For load/store instructions, the multiplexer selects the immediate value path, while for add/subtract instructions, it selects the register file output.
*  The controller is responsible for controlling the multiplexers to ensure the correct data paths are selected based on the instruction being executed.
* Data from the register file needs to be connected to the data input of the memory component, typically for store operations. This data comes from the register specified by the instruction's third field (rt), and it's already available for connection.
* Once all connections are properly made and controlled by the controller, the datapath ensures that the correct operations are performed based on the instruction being executed.

### DATAPATH+CONTROL
<img width="700" alt="300" src="https://github.com/poojarynikitha/Adding-sw-instruction/assets/126642704/2509ca35-b63d-4eae-b4a3-da4d378b3dc5">

