## Get started with CMSIS on the Cortex-M55 processor 
let’s look at vector multiplication using arm_mult_q31() from the CMSIS-DSP software library.

## Cortex-M7
* Arm Compiler 6 uses 32-bit multiply instructions (SMMUL). 
## Cortex-M55 processor 
* Uses vector multiply instructions and the Q registers (VQDMULH).
* Helium reuses the registers in the FPU as vector registers
* Each vector register is 128-bits wide. With Helium, the load, add, multiply, and store operations can be done using 128-bit values shown in the Q registers:

![image](https://user-images.githubusercontent.com/74220592/155687432-7410cfd1-1f4c-49c6-a088-46e5e3d87145.png)

## CMSIS Test Framework
* Can be used to do performance comparisons across the wide variety of functions provided by the CMSIS DSP library. 
* This is a great way to get started doing performance analysis without the need to write any software.

## Reference Source
https://community.arm.com/arm-community-blogs/b/tools-software-ides-blog/posts/how-to-use-the-arm-cortex-m55-processor-with-the-open-source-cmsis-library