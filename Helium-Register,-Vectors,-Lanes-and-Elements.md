# Helium registers

- Register, Vectors, Lanes and Elements: instruction as VADD.16 q0, q0, q5

![image](https://user-images.githubusercontent.com/74220592/156121776-61bd47e3-6dae-4f7b-b417-43bbf42a0f9c.png)

## A 128-bit Helium vector element sizes and corresponding data type:

- Two 64-bit integers(_int64x2, uint64x2_)

- Four 32-bit integers or single precision float(_int32x4, uint32x4, float32x4_)

- Eight 16-bit integers or half precision float(_int16x8, uint16x8, float16x8)_

- Sixteen 8-bit integers(_int8x16, uint8x16_)

## Predication register
- Let user selectively perform operations on lanes in a vector. 

- The _predication mask_ specifies which lanes are processed.