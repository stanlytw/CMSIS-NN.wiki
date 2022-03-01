# What is Helium

- The M-Profile Vector Extension (MVE) for the Arm Cortex-M processor series

- Extension of the Armv8.1-M architecture

- Delivers a significant performance increase for ML and DSP applications.

- Processing data with **_SIMD_**(Single-Instruction Multiple Data) methodology. e.g: adds **_four pairs of 32-bit values_** together
![image](https://user-images.githubusercontent.com/74220592/156118917-3c291715-5a98-41b7-b8e5-6c76e906c416.png)


![image](https://user-images.githubusercontent.com/74220592/156118953-3b5a4afb-dc35-465e-9742-c72359296cf6.png)

-Four 32-bit values(4 lanes), operations in the diagram are independent for each lane. Any overflow or carry from lane 0 does not affect lane 1.


# Helium Features
- Use _128-bit_ vectors(regisetr).

- Reuse floating point registers.

- Provide instructions to perform vector add and multiply.

- Includes _8 vector registers_.

- Includes both regular registers and vector registers.

- Includes _loop prediction_ and _lane prediction_.

#  Intrinsics targeted for DSP instruction: e.g:
- vld2q, which loads blocks of data from memory and writes them to the destination register

- vrmlsldavhaq, for the multiplication of complex numbers.



# Reference Source
- https:  developer.arm.com documentation 102102 0103