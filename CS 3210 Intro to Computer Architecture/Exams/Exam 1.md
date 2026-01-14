---
tags:
  - CS321
  - Exam
---
# Exam 1
1) _Write an ARMv8 procedure which returns the address of the middle value in an array of 64-bit integers. The procedure takes two parameters: the base address of the array and the number of elements in the array, in that order. For the purposes of this exercise, define "middle" to mean the index which corresponds with the size integer-divided by two; the size of the array is not necessarily even._

X0 = base address of array
X1 = length of array
```LEGv8
	ADD  X19, XZR, XZR   // X19 = 0 + 0
main_loop:
	LSR  X1, X1, #1      // length / 2, middle element
	LSL  X1, X1, #3      // length / 2 * 8, address of middle element
	ADD  X0, X0, X1      // add middle element address to base address
	BR   LR              // branch to return address
```

2) _Encode the program given in problem 1 (reproduced below) into machine code. Use binary (base 2) to write your encoded instructions, one per line. Also, write a space between each field in the instruction. For instance, the instruction:_
`ADD X19, XZR, XZR`
should be written:
10001011000 11111 000000 11111 10011

Assume that the label important_procedure occurs on the next line following
the unconditional branch.

Program text:
```LEGv8
ADD X19 XZR XZR // X19 = 0, the address of the counter
main_loop:
LDUR X9, [X19, #0]
ADDI X9, X9, #1
STUR X9, [X19, #0]
BL important_procedure
B main_loop
```

| Instruction              | Binary machine code                              |
| ------------------------ | ------------------------------------------------ |
| `ADD X19, XZR, XZR`      | 10001011000 \| 11111 \| 000000 \| 11111 \| 10011 |
| `LDUR X9, [X19, #0]`     | 11111000010 \| 000000000 \| 00 \| 10011 \| 01001 |
| `ADDI X9, X9, #1`        | 1001000100 \| 000000000001 \| 01001 \| 01001     |
| `STUR X9, [X19, #0]`     | 11111000000 \| 000000000 \| 00 \| 10011 \| 01001 |
| `BL important_procedure` | 100101 \| 00000000000000000000000010             |
| `B main_loop`            | 000101 \| 11111111111111111111111100             |


3) _Write the following base-10 integers as 64-bit two's-complement hexadecimal numbers._
a) 0
64 0s
0x0000000000000000

b) 10
60 0s + 1010
0x000000000000000A

c) -1
64 1s
0xFFFFFFFFFFFFFFFF

d) 7
60 0s + 0111
0x0000000000000007

e) -15
15  = 60 0s + 1111
-15 = 60 1s + 0000 + 1 = 60 1s + 0001
0xFFFFFFFFFFFFFFF1

4) _Decode the following instructions. If the instruction is a branch--since the branch target name is lost--simply write the number of instructions (positive or negative) that the jump moves control where you would ordinarily write the branch target name. All integers (and register numbers) in your output should be written in base 10._
a) 10010001000000000000110101001101
b) 11101011000101000000001001101001
c) 11111000000001100000000101101010
d) 10110100111111111111111111001100
e) 11010010110011111111111111101110

Grab the first 11 bits to get the opcode and find the instruction, go from there with help of 2.5 and 2.10

a) 10010001000 | 000000000110101001101
	$10010001000_2$ = $1160_{10}$ = `ADDI` - I type
	opcode              immediate           Rn        Rd
	1001000100 | 000000000011 | 01010| 01101
	   ADDI                  3                        10         13
	Thus,
	`ADDI X13, X10, #3`

b) 11101011000 | 101000000001001101001
	$11101011000_2$ = $1880_{10}$ =  `SUBS` - R type
	  opcode           Rm          shamt     Rn         Rd
	11101011000 | 10100 | 000000 | 10011 | 01001
	`SUBS`                 20             0            19         9
	Thus,
	`SUBS X9, X19, X20`
	
c) 11111000000 | 001100000000101101010
	$11111000000_2$ = $1984_{10}$ = `STUR` - D type
	   opcode           address       op2     Rn       Rt
	11111000000 | 001100000 | 00 | 01011 | 01010
	   `STUR`                  96              0        11         10
	   Thus,
	   `STUR X10, [X11, #96]`
d) 10110100111 | 111111111111111001100
	$10110100111_2$ = $1447_{10}$ = `CBZ` - CB type
	 opcode        immed./address         Rt
	 10110100  | 1111111111111111110 | 01100
	   `CBZ`                  -2??                          12
	   Thus,
	   `CBZ X12, -2`
e) 11010010110 | 011111111111111101110
	$11010010110_2$ = $1686_{10}$ = `MOVZ` - IM type
	   opcode   shift  MOV_immediate    Rd
	110100101 | 10 | 0111111111111111 | 01110
	  `MOVZ`        3(32)       32767              14
	  Thus,
	  `MOVZ X14, #32767, LSL #32`
	

5) _Consider two different implementations of the same instruction set architecture. The instructions can be divided into four classes according to their CPI (classes A, B, C, and D). P1 with a clock rate of 2.5 GHz and CPIs of 1, 2, 3, and 3, and P2 with a clock rate of 3 GHz and CPIs of 2, 2, 2, and 2._ Given a program with a dynamic instruction count of 1.0E6 instructions divided into classes as follows: 10% class A, 20% class B, 50% class C, and 20% class D:
a) What is the global CPI for each implementation?
	$CPI_{global}$  = $CPI_A \times 10\% + CPI_B \times 20\% + CPI_C \times 50\% + CPI_D \times 20\%$
	$CPI_{global} P_1$ = $1\times10\% + 2\times20\% + 3\times50\% + 3\times2\%$ = 2.6
	$CPI_{global} P_2$ = $2\times10\% + 2\times20\% + 2\times50\% + 2\times2\%$ = 2.0
b) Find the clock cycles required in both cases.
	Number of clock cycles = $\mbox{CPI}_{\mbox{global}} \times \mbox{Instruction count}$ 
	$\mbox{cycles}_{p1}$ = $2.6 \times 10^6$ cycles
	$\mbox{cycles}_{p2}$= $2.0 \times 10^6$ cycles


time = $\frac{\mbox{cycles}}{\mbox{frequency}}$
$\mbox{time}_{p1}$ = $(2.6\times10^6) / (2.5\times10^9)$ = $1.04\times10^{-3}$ seconds
$\mbox{time}_{p2}$ = $(2.0\times10^6) / (3.0\times10^9)$ = $0.67\times10^{-3}$ seconds