---
tags:
  - CS321
  - Notes
---

[[Appendix A.2 Gates, Truth Tables, and Logic Equations| Previous Section]] | [[Appendix A.5 Constructing a Basic Arithmetic Logic Unit| Next Section]] 
# Combinational Logic
## Decoders
One logic block that is used in building larger components is a **decoder**. The most common type has an $n$-bit input and $2^n$ output. The decoder translates the $n$-bit input into a signal that corresponds to the binary value of the $n$-bit input. The outputs are thus usually numbered, say Out0 or Out1. If the value of the input is $i$, then Out$i$ will be true and all other outputs will be false. Below is a 3-bit decoder and it's truth table. Also known as a 3-to-8 decoder.
![[Decoder.png]]

| Input | Output7 | Output6 | Output5 | Output4 | Output3 | Output2 | Output1 | Output0 |
| ----- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 000   | 0       | 0       | 0       | 0       | 0       | 0       | 0       | 1       |
| 001   | 0       | 0       | 0       | 0       | 0       | 0       | 1       | 0       |
| 010   | 0       | 0       | 0       | 0       | 0       | 1       | 0       | 0       |
| 011   | 0       | 0       | 0       | 0       | 1       | 0       | 0       | 0       |
| 100   | 0       | 0       | 0       | 1       | 0       | 0       | 0       | 0       |
| 101   | 0       | 0       | 1       | 0       | 0       | 0       | 0       | 0       |
| 110   | 0       | 1       | 0       | 0       | 0       | 0       | 0       | 0       |
| 111   | 1       | 0       | 0       | 0       | 0       | 0       | 0       | 0       |
## Multiplexors
One basic logic functions used quite often is the **multiplexor**. Properly more aptly called a *(data) selector*, its output is one of the input which is selected by a control. We can represent one by doing $(A \land S) \lor (B \land S) = C$
![[Multiplexor.png]]
Multiplexors can be created with any number of inputs. For $n$ data inputs, there will need to be $|log_2n|$ selector inputs. Thus, a multiplexor basically consists of three aprts
1. A decoder that generates $n$ signals, each indicating a different input value
2. An array of $n$ AND gates, each combing one of the inputs with a  signal from the decoder
3. A single large OR gate that incorporates the outputs of the AND gates

To associate the inputs with selector values, we often label the data inputs numerically (1, 2, ... $n-1$) and interpret the data selector inputs as a binary number.
## Two-Level Logic and PLAs
As pointed out  in [[Appendix A.2 Gates, Truth Tables, and Logic Equations#^b73261|Appendix A.2]], any logical function can be implemented using purely AND, OR, and NOT functions. IN fact, any logic function can be written in a form where every input is either a true or complemented variable and there are only two levels of gates-AND and OR-- with a possible inversion on the final output. Such a representation is called a *two-level representation*, and there are two forms, called **sum of products** and **product of sums**. A sum of products representation is a logical sum (OR) of products (AND). A product of sums is just the opposite.

>[!example] Sum of Products
>Show the sum of products representation for the following truth table $D$.
>
>|Input A | Input B | Input C| Output D|
>|---|---|---|---|
>|0|0|0|0|
>|0|0|1|1|
>|0|1|0|1|
>|0|1|1|0|
>|1|0|0|1|
>|1|0|1|0|
>|1|1|0|0|
>|1|1|1|1|
>There are four product terms, since the function $D$ is true (1) for four different input combinations. These are:
>$$
>\begin{aligned}
>& \lnot A \land \lnot B \land C\\
>& \lnot A \land B \land C\\
>& A \land \lnot B \land \lnot C\\
>& A \land B \land C
>\end{aligned}
>$$
>Note that only those truth table entries for which the function is true generate terms in the equation.

We can use this relationship between a truth table and a two-level representation to generate a gate-level implementation of any set of logic functions. 

The sum of products representation corresponds to a common structured-logic implementation called a **programming logic array (PLA)**. A PLA has a set of inputs and corresponding input complements (which can be implemented with a set of inverters), and two states of logic. The first stage is an array of AND gates that form a set of *product terms* (*minterms*); each product term can consist of any of the inputs or their complements. The second stage is an array of OR gates, each of which forms a logical sum of any number of the product terms.
A PLA can directly implement the truth table of a set of logic functions with multiple inputs and outputs. Since each entry where the output is true requires a product term, there will be a corresponding row in the PLA. Each output corresponds to a potential row of OR gates in the second stage. The number of OR gates corresponds to the number of truth table entries for which the output is true. The total size of a PLA is equal to the sum of the size of the AND gate array and the size of the OR gate array.
A PLA has two things that make it efficient. First, only true outputs have any logic gates associated with them. Second, each different product term will have only one entry in the PLA, even if its used in multiple outputs.

![[PLA.png]]
![[PLADots.png]]
## ROMs
**Read-only memory (ROM)** can be used to implement a set of logic functions. It has a set of locations that can be read; however, these contents are fixed. There are also programmable ROMs and erasable ROMs.
A ROM has a set of input address lines and a set of outputs. The number of addressable entries in the ROM determines the number of address lines; if the ROM contains $2^n$ addressable entries, called the height, then there are $m$ input lines. The number of bits in each addressable entry is equal to the number of output bits and is sometimes called the width. The total number of bits in the ROM is equal to the height times the width.

A ROM can encode a collection of logic functions directly from the truth table. For example, if there are $n$ functions with $m$ inputs, we need a ROM with $m$ address lines (and $2^m$ entries) with each entry being $n$ bits wide. If the truth table is organized so that the sequence of entries in the input portion constitutes a sequence of binary numbers, then the output portion gives the ROM contents in order as well.

ROMs and PLAs are closely related. A ROM is fully decoded, containing a full output word for every possible input combination. A PLA is only partially decoded. This means the ROM will always have more entries. Thus, PLAs are generally more efficient, but ROMs have the advantage of being able to implement any logic function with the matching number of inputs and outputs which makes it easier to change the ROM contents.
## Don't Cares
Sometimes we don't care what the output value is because another output is true or because a subset of the input combinations determines the values of the outputs. These are known as *don't care* situations and make it easier to optimize logic function implementations.

There are two types: output don't cares and input don't cares, both of which can be represented in a truth table. 
Output don't cares arise when we don't care about the value of an output for some combinations. They appear as Xs in the output portion of a truth table. When an output is a don't care for some input combination, the designer or logic optimization program is free to make the output true or false for that input combination.
Input don't cares arise when an output depends on only some of the inputs, and they are are also shown as Xs.

>[!example] Don't Cares
>Consider a logic function with inputs A, B, and C defined as follows
>- If A or C is true, then output D is true, whatever the value of B
>- If A or B is true, then output E is true, whatever the value of C
>- Output F is true if exactly one of the inputs is true, although we don't care about the value of F, whenever D and E are both true.
>
>Here's the full truth table, without don't cares:
>
>| Input A | Input B | Input C | Output D | Output E |Output  F |
>|---|---|---|---|---|---|
>|0|0|0|0|0|0|
>|0|0|1|1|0|1|
>|0|1|0|0|1|1|
>|0|1|1|1|1|0|
>|1|0|0|1|1|1|
>|1|0|1|1|1|0|
>|1|1|0|1|1|0|
>|1|1|1|1|1|0|
>This requires seven product terms without optimization. The truth table written with output don't cares looks like this:
>
>| Input A | Input B | Input C | Output  D | Output E | Output F |
>|---|---|---|---|---|---|
>|0|0|0|0|0|0|
>|0|0|1|1|0|1|
>|0|1|0|0|1|1|
>|0|1|1|1|1|X|
>|1|0|0|1|1|X|
>|1|0|1|1|1|X|
>|1|1|0|1|1|X|
>|1|1|1|1|1|X|
>If we also use the input don't cares, this truth table can be further simplified: 
>
>| Input A | Input B |Input  C | Output D | Output E | Output F |
>|---|---|---|---|---|---|
>|0|0|0|0|0|0|
>|0|0|1|1|0|1|
>|0|1|0|0|1|1|
>|X|1|1|1|1|X|
>|1|X|X|1|1|X|
>This simplified truth table requires a PLA with four minterms, or it can be implemented in discrete gates with one two-input AND gate and three OR gates (two with three inputs and one with two inputs). This compares to the original truth table that had seven minterms and would have required four AND gates.

Logic minimization is critical to efficiency. One tool useful for hand minimization of random logic is Karnaugh maps_. They represents the truth table graphically, so that product terms that may be combine dare easily seen.
## Arrays of Logic Elements
Many of the combinational operations to be performed on data have to be done to an entire word (64 bits of data). Thus we often want to build an array of logic elements, which we can represent simply by showing that a given operation will happen to an entire collection of inputs. Inside a machine, much of the time we want to select between a pair of _buses_. A __bus__ is a collection of data lines that is treated together as a single logical signal.

For example, in the LEGv8 instruction set, the result of an instruction that is written into a register can come from one of two sources. A multiplexor is used to choose which of the two buses will be written into the Result register. The 1-bit multiplexor from above will need to be replicated 64 times.

We indicate that a signal is a bus rather than a single 1-bit line by showing it with a thicker line in a figure. Most buses are 64 bits wide; those that aren't are explicitly labeled with their width. When we show a logic unit whose inputs and outputs are buses, this means that the unit must be replicated a sufficient number of times to accommodate the width of the input.

Below is a multiplexor that selects between a pair of 64-bit buses and how this expands in terms of 1-bit-wide multiplexors. Sometimes we need to construct an array of logic elements where the inputs for some element sin the array are outputs from earlier elements. For example, this is how a multibit-wide ALU is constructed. In such cases, we must explicitly show how create wider arrays, since the individual elements of the array are no longer independent, as they are in the case of a 64-bit wide multiplexor.
![[MultiplexBus.png]]