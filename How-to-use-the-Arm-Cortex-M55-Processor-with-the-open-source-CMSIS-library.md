## Get started with CMSIS on the Cortex-M55 processor 
let’s look at vector multiplication using arm_mult_q31() from the CMSIS-DSP software library.

## Cortex-M7
* Arm Compiler 6 uses 32-bit multiply instructions (SMMUL). 
## Cortex-M55 processor 
* uses vector multiply instructions and the Q registers (VQDMULH).
* Helium reuses the registers in the FPU as vector registers
* Each vector register is 128-bits wide. With Helium, the load, add, multiply, and store operations can be done using 128-bit values shown in the Q registers:

