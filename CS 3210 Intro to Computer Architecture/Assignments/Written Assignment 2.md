---
tags:
  - CS321
  - Assignment
---
# Written Assignment 2
**2.1 For the following C statement, write the corresponding LEGv8 assembly code. Assume that the C variables `f`, `g`, and `h`, have already been placed in registers `X0`, `X1`, and `X2` respectively. Use a minimal number of LEGv8 instructions.**
```C
f = g + (h - 5)
```

```LEGv8
SUBI X0,X2,#5  // f = h - 5
ADD X0,X1,X0   // f = g + f
```

**2.4 For the LEGv8 assembly instructions below, what is the corresponding C statement? Assume that the variables `f`, `g`, `h`, `i`, and `j` are assigned to registers `X0`, `X1`, `X2`, `X3`, and `X4`, respectively. Assume that the base address of the arrays A and B are in registers `X6` and `X7`, respectively.**
```LEGv8
LSL   X9,X0,#3     // X9 = f * 8
ADD   X9,X6,X9     // X9 = &A[f]
LSL   X10,X1,#3    // X10 = g * 8
ADD   X10,X7,X10   // X10 = &B[g]
LDUR  X0,[X9,#0]   // f = A[f]

ADDI  X11,X9,#8    // X11 = A[f+1]
LDUR  X9,[X11,#0]  // X9 = A[f+1]
ADD   X9,X9,X0     // X9 = A[f+1] + A[f]
STUR  X9,[X10,#0]  // B[g] = X9 = A[f+1] + A[f]
```

Thus, the converted C code is
```C
B[g] = A[f+1] + A[f]
```


**2.6 Show how the value `0xabcdef12` would be arranged in memory of a little-endian and a big-endian machine. Assume the data are stored starting at address 0 and that the word size is 4 bytes.**
Little-endian:
12 | ef | cd | ab       (data)
0  |  4 |   8 |  16       (address)

Big-endian:
ab | cd | ef | 12        (data)
 0   | 4  | 8  | 12        (address)


**2.10 For each LEGv8 instruction in Exercise 2.9, show the value of the opcode (Op), source register (Rn), and target register (Rd or Rt) fields. For the I-type instructions, show the value of the immediate field, and for the R-type instructions, show the value of the second source register (Rm)**
2.9 instructions
```LEGv8
ADDI  X9,X6,#8
ADD   X10,X6,XZR
STUR  X10,[X9,#0]
LDUR  X9,[X9,#0]
ADD   X0,X9,X10
```

instruction format and opcode from textbook 2.10 which has a big list of them
rm = second register source operand (XZR (0) is 31)
rn = first register source operand
rd/rt = register destination operand/result

| instruction | type | opcode | immediate | rm | rn | rd/rt |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| `ADDI X9,X6,#8` | I | 580 | 8 |  | 6 | 9 |
| `ADD X10,X6,XZR` | R | 1112 |  | 31 | 6 | 10 |
| `STUR X10,[X9,#0]` | D | 1984 |  |  | 9 | 10 |
| `LDUR X9,[X9,#0]` | D | 1986 |  |  | 9 | 9 |
| `ADD X0,X9,X10` | R | 1112 |  | 10 | 9 | 0 |


**2.14 Provide the instruction type and hexadecimal representation of the following instruction:**
`STUR  X9,[X10,#32]`

D-type
d-type rep = opcode | address | op2 | rn | rt
              11           9          2      5    5  bits 
$32_{10}$  in 9 bits is = $000100000_2$
op2 = $00_2$
rn = $10_{10}$ = $01010_2$
rt = $9_{10}$ = $01001_{2}$
thus, the binary rep. = 11111000000 | 000100000 | 00 | 01010 | 01001
converted into hex = 0xf8020149

So, D-type 0xf8020149


**2.16 Provide the instruction type, assembly language instruction, and binary representation of the instruction described by the following LEGv8 fields:**
`op=0x7c2, Rn=12, Rt=3, const=0x4`

$\mbox{0x7c2}_{16}$ = $1986_{10}$ = $11111000010_{2}$ = `LDUR`
Rn = register X12
Rt = register X3
const = #4 = address
So the instruction is 
`LDUR X3, [X12, #4]`

`LDUR` is *D-type*, so the format is
```
opcode | address | op2 | Rn | Rt
  11       9        2     5   5   bits
```
This specific instruction is
11111000010 | 000000100 | 00 | 01100 | 00011
or
1111 1000 0100 0000 0100 00001 1000 0011


**2.19 Find the shortest sequence of LEGv8 instructions that extracts bit 16 down to 11 from register `X10` and uses the value of this field to replace bits 31 down to 26 in register `X11` without changing the other bits of registers `X10` or `X11`. (Be sure to test your code using `X10 = 0` and `X11 = 0xffffffffffffffff`. Doing so may reveal a common oversight.)**
8 instructions
```LEGv8
ORRI  X12,XZR,#0x3f  // create 6 bit mask
LSL   X12,X12,#11   // shift bit mask by 11
AND   X13,X10,X12 // apply mask
LSL X13,X13,#15 // shift masked bits from 16-11 to 31-26 (15 bits)
MOVZ  X12,#0xfc00, LSL #16 // create mask for bits 31-26 set to 1 and the rest to 0
EORI  X12,X12,#-1 // inverts all bits
AND   X11,X11,X12 // clears bits 31-26
ORR   X11,X11,X13 // insert extracted bits from X10
```

**2.26 Translate the following C code to LEGv8 assembly code. Use a minimum number of instructions. Assume that the values of `a`, `b`, `i`, and `j` are in registers `X0`, `X1`, `X10`, and `X11`, respectively. Also assume that register `X2` holds the base address of the array D.**
```C
for (i = 0; i < a; i++) {
	for (j = 0; j < b; j++) {
		D[4*j] = i + j;
	}
}
```


Can be translated into the following LEGv8 code
```LEGv8
		MOV X10, XZR          // i = 0
loop1:  
		CMP X10, X0           // compare i to a
        B.GE exit1            // if i>= a, go to exit1
        MOV X11, XZR          // j = 0
loop2:
		CMP X11, X1           // compare j to b
		B.GE exit2            // if j>=b, go to exit2
		ADD X12, X10, X11     // temp X12 = i + j
		LSL X13, X11, #5      // X13 = 32*j (4*j for code, and *8 because it's 8 bytes)
		STUR  X12, [X2, X13]  // D[X13] = D[4*j] = i + j
		ADDI X11, X11, #1     // j++
	    B loop2
exit2:  
		ADDI X10, X10, #1     // i++
		B loop1
exit1:
```


**2.27 How many LEGv8 instructions does it take to implement the C code from Exercise 2.26? If the variables `a` and `b` are initialized to 10 and 1 and all elements of D are initially 0, what is the total number of LEGv8 instruction executed to complete the loop?**
13 instructions

Each loop goes through 14 instructions, for a total of 10 times. Add the beginning `MOV` and the final `CMP` and `B.GE` to get a total of 143.

**2.28 Translate the following loop into C. Assume that the C-level integer `i` is held in register `X10`, `X0` holds the C-level integer called `result`, and `X1` holds the base address of the integer `MemArray`.**
```LEGv8
       ORR   X10,XZR,XZR  // int i;
LOOP:  LDUR  X11,[X1,#0]  // X11 = *MemArray 
	   ADD   X0,X0,X11    // result += *MemArray
	   ADDI  X1,X1,#8     // *MemArray += 8 (next loop)
	   ADDI  X10,X10,#1  // i++
	   CMPI  X10,100    // i < 100
	   B.LT  LOOP
```

Translates into the following C code:
```C
int i;
for (i = 0; i < 100; i++) {
	result += MemArray[i];
}
return result;
```


**2.29 Rewrite the loop from Exercise 2.28 to reduce the number of LEGv8 instructions executed. Hint: Notice that variable `i` is only used for loop control.**
```LEGv8
	  ADDI X10, X1, #792    // #792 is 99*8
loop: LDUR X11, [X10, #0]
	  ADD  X0, X0, X11     // result += X11
	  SUBI X10,X10, #8     // *MemArray -= 8
	  CMP  X10, X1
	  B.GE loop
```

**2.36 Consider the following code:
*`LDURB X10, [X11, #0]`*
*`STUR X10, [X11, #8]`*
Assume that the register X11 contains the address 0×10000000 and the data at
address is 0×1122334455667788.
2.36.1 What value is stored in 0×10000008 on a big-endian
machine?**
0x1122334455667788
Store first byte 0x11 at 0×10000008
So 0x11
**2.36.2 What value is stored in 0×10000008 on a little-endian
machine?**
0x8877665544332211
Store first byte 0x88 at 0×10000008
So 0x88