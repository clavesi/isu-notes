---
tags:
  - CS321
  - Notes
---

[[Appendix A.3 Combinational Logic| Previous Section]] | [[Appendix A.6 Faster Addition - Carry Lookahead| Next Section]] 
# Constructing a Basic Arithmetic Logic Unit
The **arithmetic logic unit (ALU)** is the brawn of the computer, the device that performs the arithmetic operations like addition and subtraction or logical operations like AND and OR.
Because the LEGv8 word is 64 bits, we need a 64-bit ALU. Let's assume that we will connect 64 1-bit ALUs to create the desired ALU.
## A 1-Bit ALU
### AND, OR, Multiplexor
![[AndOrALU.png]]
The 1-bit logical unit for AND and OR looks like the above. The multiplexor on the right then selects $a \land b$ or $a \lor b$ depending on whether the value in $Operation$ is 0 or 1. The line that controls the multiplexor is shown in color to distinguish it from lines containing data. 

### Addition
![[ALUAdder.png]]
The next function to include is addition. AN adder must have two inputs for the operands and a single-bit output for the sum. There must be a second output to pass on the carry, called $CarryOut.$ Since the Carryout from the neighbor adder must be included as an input, we need a third input, called the $CarryIn$.
We can specify the outputs of addition based on its inputs.

| a   | b   | CarryIn | CarryOut | Sum | Comments         |
| --- | --- | ------- | -------- | --- | ---------------- |
| 0   | 0   | 0       | 0        | 0   | $0+0+0=00_{two}$ |
| 0   | 0   | 1       | 0        | 1   | $0+0+1=01_{two}$ |
| 0   | 1   | 0       | 0        | 1   | $0+1+0=01_{two}$ |
| 0   | 1   | 1       | 1        | 0   | $0+1+1=10_{two}$ |
| 1   | 0   | 0       | 0        | 1   | $1+0+0=01_{two}$ |
| 1   | 0   | 1       | 1        | 0   | $1+0+1=10_{two}$ |
| 1   | 1   | 0       | 1        | 0   | $1+1+0=10_{two}$ |
| 1   | 1   | 1       | 1        | 1   | $1+1+1=11_{two}$ |
We can express the output functions Carryout and Sum as logical equations which can then be implemented with logic gates.

Doing CarryOut, let's figure out an equation based on the truth table rows that have CarryOut = 1
$$
\mbox{CarryOut} = (b \land \mbox{CarryIn}) \lor (a \land \mbox{CarryIn}) \lor (a \land b) \lor (a \land b \land \mbox{CarryIn})
$$
If $a \cdot b \cdot \mbox{CarryIn}$ is true, then all of the other three terms must also be true, so we can leave it out, simplifying the equation to
$$
\mbox{CarryOut} = (b \land \mbox{CarryIn}) \lor (a \land \mbox{CarryIn}) \lor (a \land b)
$$![[CarryOutAdder.png]]
The adder block fir the CarryOut signal consists of three AND gates and one OR gate. The three AND gates correspond to the three parenthesized terms of the formula and the OR sums them.

The Sum bit is set when exactly when one input is 1 or when all three inputs are 1. The Sum results in a complex Boolean equation.
$$
\mbox{Sum} = (a \land \lnot b \land \lnot \mbox{CarryIn}) \lor (\lnot a \land b \land \lnot \mbox{CarryIn}) \lor (\lnot a \land \lnot b \land \mbox{CarryIn}) \lor (a \land b \land \mbox{CarryIn})
$$
Combining the CarryOut and the Sum and simplifying, we get
![[FullAdder.png]]
Which consists of 2 ANDs, 2 XORs, and 1 OR


Combining the AND, OR, and Adder together, we can get a 1-bit ALU that can perform all three using a multiplexor
![[ALUANDOrAdder.png]]
## A 64-Bit ALU
![[64BitALU.png]]
A 64-bit ALU can be created by just connecting adjacent 1-bit ALUs. Just like a pebble rippling in a lake, the carry out of the least significant bit (Result0/last bit) can ripple all the way through the adder, causing a carry out of the most significant bit (Result31/first bit). Hence, we just created a _ripple carry_ adder. A faster method is implemented in [[Appendix A.6 Faster Addition - Carry Lookahead]].

Subtraction is the same as adding the negative version of an operand, and this is how adders perform subtraction. Recall that we use [[2.4 Signed and Unsigned Numbers#Negation|two's complement]] to negate a number which involves inverting all the bits and adding 1. To invert each bit, we add a 2:1 multiplexor that chooses between $b$ and $\lnot b$. But we still need to add 1...
Notice that when we connect these ALUs together, the least significant bit's CarryIn is useless for addition. If we set it to 1, we can do the final part of subtraction. And thus, we can end up with $a-b$.
![[1bitALUNegative.png]]

A LEGv8 ALU also needs a NOR function. We can use much of our hardware already. This comes from [[Appendix A.2 Gates, Truth Tables, and Logic Equations#^667ecd|DeMorgan's law]] which says that
$$
\lnot(a \lor b) = \lnot a \lor \lnot b
$$
Since we already have AND and NOT b, we just need to add NOT a to the ALU.
![[ALUNor.png]]
## Tailoring the 64-Bit ALU to LEGv8
These four operations—add, subtract, AND, OR—are found in the ALU of almost every computer. But the design is incomplete.
One instruction still needed is compare and branch zero (`CBZ`). For the ALU to perform `CBZ`, we first need to expand the three-input multiplexor above to add an input for the CBZ result. We call that new input Pass and use it only for CBZ.
![[64BitFullALU.png]]

We must also support conditional branch instructions. These branch either if two registers are equal or if they are unequal. The easiest way to test equality is to subtract b from a and then test to see if the result is 0.
Thus, if we add hardware to test if the result is 0, we can test for equality. The simple way is to OR all the outputs and then invert that output.
$$
\mbox{Zero} = \lnot(\mbox{Result63} \lor \mbox{Result62} \lor \mbox{...} \lor \mbox{Result1} \lor \mbox{Result0} \lor)
$$

And here is the final result
![[64BitFullALUZero.png]]

And here are the values  of the three ALU control lines, Bnegate, and Operation, and the corresponding ALU operations.

| ALU control lines | Function         |
| ----------------- | ---------------- |
| 0000              | AND              |
| 0001              | OR               |
| 0010              | add              |
| 0110              | subtract         |
| 0111              | set on less than |
| 1100              | NOR              |

Now, with that in mind, we can use the actual symbol, which is also used for an adder, so a label of ALU or Adder is used.
![[ALUSymbol.png]]
