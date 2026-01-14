---
tags:
  - CS321
  - Assignment
---
# Written Assignment 1
**1.1 Aside from the smart cell phones used by a billion people, list and describe four other types of computers.**
- PC's
	- Designed for use by a single person and incorporates things like graphics, keyboard, and a mouse
- Servers
	- Designed to handle a large amount of work and users and are usually accessed via a network
-  Supercomputers
	- The highest performance of computers with thousands of processors and terabytes of memory. Very expensive and usually set up like servers
- Embedded computers
	- A computer inside another computer designed for running a single application or collection of software


**1.3 Describe the steps that transform a program written in a high-level language such as C into a representation that is directly executed by a computer processor.**
It's compiled into assembly language which is then compiled into a machine language


**1.4 Assume a color display using 8 bits for each of the primary colors
(red, green, blue) per pixel and a frame size of 1280 × 1024.**
*a. What is the minimum size in bytes of the frame buffer to store a frame?*
1280x1024 = 1,310,720 pixels
1,310,720 * 3 bytes = 3,932,160 bytes in one frame

*b. How long would it take, at a minimum, for the frame to be sent over a 100 Mbit/s network?*
3932160\*8=31457280 bits
31457280 / 100,000,000 bits/s = 0.315 seconds


**1.5 Consider three different processors P1, P2, and P3 executing the same instruction set. P1 has a 3 GHz clock rate and a CPI of 1.5. P2 has a 2.5 GHz clock rate and a CPI of 1.0. P3 has a 4.0 GHz clock rate and has a CPI of 2.2.**
*a. Which processor has the highest performance expressed in instructions per second?*
P1 = 3x10^9 / 1.5    = 2x10^9
P2 = 2.5x10^9 / 1    = 2.5x10^9
P3 = 4x10^9 / 2.2    = 1.818x10^9
So P2 has the highest performance

*b. If the processors each execute a program in 10 seconds, find the number of cycles and the number of instructions.*
Cycles of P1 = 10 x 3x10^9       = 30x10^9
Cycles of P2 = 10 x 2.5x10^9    = 25x10^9
Cycles of P3 = 10 x 4x10^9       = 40x10^9

\# instructions of P1 =  30x10^9/1.5 = 20x10^9
\# instructions of P2 = 25x10^9/1 = 25x10^
\# instructions of P3 = 40x10^9/2.2 = 18.18x10^9

*c. We are trying to reduce the execution time by 30%, but this leads to an increase of 20% in the CPI. What clock rate should we have to get this time reduction?*
30% decrease in time from b) = 7 seconds
20% increase in CPI = 1.2 x old CPI

New CPI of P1 = 1.8
New CPI of P2 = 1.2
New CPI of P3 = 2.6

CPU time = \# instructions x CPI / time
CPU time of P1 = 20x10^9 x 1.8 / 7 = 5.14 GHz
CPU time of P2 = 25x10^9 x 1.2 / 7 = 4.28 GHz
CPU time of P3 = 40x10^9 x 2.6 / 7 = 6.75 GHz


**1.7 Compilers can have a profound impact on the performance of an application. Assume that for a program, compiler A results in a dynamic instruction count of 1.0E9 and has an execution time of 1.1 s, while compiler B results in a dynamic instruction count of 1.2E9 and an execution time of 1.5 s.**
*a. Find the average CPI for each program given that the processor has a clock cycle time of 1 ns.*
CPI = Execution time / Instruction count
Compiler A = 1.1 / 1.0E9 = 1.1
Compiler B = 1.5 / 1.2E9  = 1.25

*b. Assume the compiled programs run on two different processors. If the execution times on the two processors are the same, how much faster is the clock of the processor running compiler A’s code versus the clock of the processor running compiler B’s code?*
(\# instructions of B x CPI of B) /( \# Instructions of A x CPI of A)
(1.2E9 x 1.25 ) / (1.0E9 x 1.1) = 1.36

c. A new compiler is developed that uses only 6.0E8 instructions and has an average CPI of 1.1. What is the speedup of using this new compiler versus using compiler A or B on the original processor?*
Use formula from b) with new processor on bottom instead
Compared to A = 1.67 times faster
Compared to B = 2.27 times faster


**1.10 Assume a 15 cm diameter wafer has a cost of 12, contains 84 dies, and has 0.020 defects/cm^2. Assume a 20 cm diameter wafer has a cost of 15, contains 100 dies, and has 0.031 defects/cm^2**
*1.10.1 Find the yield for both wafers.*
die area = wafer area/dies per wafer
yield = 1 / (1+(defects per area x die area / 2))^2

15 cm die area = PI x 7.5&^2 / 84 = 2.10 cm^2
15 cm yield = 1 / (1+(.02 x 2.1 / 2))^2 = .959

20 cm die area = PI x 10^2 / 100 = 3.14 cm^2
20 cm yield = 1 / (1+(.031 x 3.14 / 2))^2 = .909

*1.10.2 Find the cost per die for both wafers.*
cost per die = cost per wafer / (dicers per wafer x yield)

15 cm cost/die = 12 / (84 x .959) = = 0.149
20 cm cost/die = 15 / (100  .909) = 0.165

*1.10.3  If the number of dies per wafer is increased by 10% and the defects per area unit increases by 15%, find the die area and yield.*
15cm die area = PI x 7.5^2 /  (84 x 1.1) = 1.91
15cm yield = 1 / (1+((.02 x 1.15) x 1.91)/2)^2 = 0.957

20cm die area = PI x 10^2 /  (100 x 1.1) = 2.86
20cm yield = 0.905

*1.10.4  Assume a fabrication process improves the yield from 0.92 to 0.95. Find the defects per area unit for each version of the technology given a die area of 200 mm^2*
defects per area = (2-2sqrt(yield)) / (sqrt(yield) * die area)
200 mm^2 = 2 cm^2

.92 defects = 0.043 defects/cm^3
.95 defects = 0.026 defects/cm^3


**1.12 Section 1.10 cites as a pitfall the utilization of a subset of the performance equation as a performance metric. To illustrate this, consider the following two processors. P1 has a clock rate of 4 GHz, average CPI of 0.9, and requires the execution of 5.0E9 instructions. P2 has a clock rate of 3 GHz, an average CPI of 0.75, and requires the execution of 1.0E9 instructions.**
*1.12.1 One usual fallacy is to consider the computer with the largest clock rate as having the highest performance. Check if this is true for P1 and P2.*
CPU time = Instructions x CPI / Clock rate
P1 = 5.0E9 x .9 / 4E9 = 1.125 s
P2 = 1.0E9 x .75 / 3E9 = .25 s
No, P1 has a higher clock rate but slower CPU time, so not true

*1.12.2 Another fallacy is to consider that the processor executing the largest number of instructions will need a larger CPU time. Considering that processor P1 is executing a sequence of 1.0E9 instructions and that the CPI of processors P1 and P2 do not change, determine the number of instructions that P2 can execute in the same time that P1 needs to execute 1.0E9 instructions.*
P1 new time = 1.0E9 x .9 / 4E9 = .225
P2 instructions => Instructions x CPI / Clock rate = .225 => I x .75 / 3E9 = .225 => I = 9E8 

*1.12.3 A common fallacy is to use MIPS (millions of instructions per second) to compare the performance of two different processors, and consider that the processor with the largest MIPS has the largest performance. Check if this is true for P1 and P2.*
MIPS = clock rate / (CPI x 10^6)

P1 MIPS = 4E9 / (.9 x 10^6) = 4444.44
P2 MIPS = 3E9 / (.75 x 10^6) = 4000
P1 MIPS > P2 MIPS, but P2 performance > P1 performance (from 1.12.1), so not true

*1.12.4 Another common performance figure is MFLOPS (millions of floating-point operations per second), defined as MFLOPS No FP operations execution time 1E6. /( ) but this figure has the same problems as MIPS. Assume that 40% of the instructions executed on both P1 and P2 are floating-point instructions. Find the MFLOPS figures for the processors*
P1 MFLOPS = (.4 x 5E9) / (1.125 x 1E6) = 1777.78
P2 MFLOPS = (.4 x 1E9) / (0.250 x 1E6) = 1600
P1 MFLOPS > P2 MFLOPS, but P2 performance > P1 performance, so not true


**1.14 Assume a program requires the execution of 50 × 10^6 FP instructions, 110 × 10^6 INT instructions, 80 × 10^6 L/S instructions, and 16 × 10^6 branch instructions. The CPI for each type of instruction is 1, 1, 4, and 2, respectively. Assume that the processor has a 2 GHz clock rate.**
*1.14.1 By how much must we improve the CPI of FP instructions if we want the program to run two times faster?*
Clock cycles = CPI_FP x \#FP instructions + CP_INT x \#INT instructions + CPI_LS x \#LS Instructions + CPI_B x \#Branch instructions

CPU Time = clock cycles / clock rate = clock cycles / 2E9
clock cycles = 512E6
CPU time = 0.256 seconds

Clock cycles / 2 = CPI_ImprovedFP x \#FP instructions + CP_INT x \#INT instructions + CPI_LS x \#LS Instructions + CPI_B x \#Branch instructions
Rearranging for CPI_ImprovedFP and you get a CPI of -4.12 which is less than 0 meaning it's impossible

*1.14.2 By how much must we improve the CPI of L/S instructions if we want the program to run two times faster?*
Rearranging the clock cycles / 2 equation from part 1, you get a CPI for the improved L/S of 0.8

*1.14.3 By how much is the execution time of the program improved if the CPI of INT and FP instructions is reduced by 40% and the CPI of L/S and Branch is reduced by 30%?*
Use clock cycles formula from part 1
Use CPU time formula from part 1

CPI_INT = 0.6 x 1 = 0.6
CPI_FP = 0.6 x 1 = 0.6
CPI_L/S = 0.7 x 4 = 2.8
CPI_B = 0.7 x 2 = 1.4

CPU time before was .256 from part 1
New CPU time is .171 seconds