---
tags:
  - CS321
  - Assignment
---
# Written Assignment 3
__3.1 What is 5ED4 - 07A4 when these values represent unsigned 16-bit hexadecimal numbers? The result should be written in hexadecimal. Show your work.__
$$
\begin{align}
& \mbox{5ED4}\\
- & \mbox{07A4} \\
\hline
& \mbox{5730}_\mbox{hex}
\end{align}$$

__3.2 What is 5DE4-07A4 when these values represent signed 16-bit hexadecimal numbers stored in sign-magnitude format? The result should be written in hexadecimal. Show your work.__
5DE4 = 01011110 11010100
07A4 = 00000111 10100100
Both are positive so the answer is the same as above
$\mbox{5730}_{\mbox{hex}}$

__3.3 Convert 5ED4 into a binary number. What makes base 16 (hexadecimal) an attractive numbering system for representing values in computers?__
5E = 94 = 01011110
D4 = 212 = 11010100
So 5ED4 = _01011110 11010100_
Since one hexadecimal digit can contain 16 different characters, one hex digit can represent 4 binary digits. Thus, two hex digits can represent one byte (8 bits).

__3.11 Assume 151 and 214 are unsigned 8-bit integers. Calculate $151+214$ using saturating arithmetic. The result should be written in decimal. Show your work.__
151 = 10010111
214 = 11010110
$$
\begin{align}
& 10010111\\
+ & 11010110\\\hline
&11111111
\end{align}
$$
Because we're doing saturated arithmetic, we clamp to the max value (not overflow), which for an 8 bit integer is 11111111, or _255_.

__3.19 Using a table similar to that shown in Figure 3.10, calculate 74 divided by 21 using the hardware described in Figure 3.11. You should show the contents of each register on each step. Assume A and B are unsigned 6-bit integers. This algorithm requires a slightly different approach than that shown in Figure 3.9. You will want to think hard about this, do an experiment or two, or else go to the web to figure out how to make this work correctly. (Hint: one possible solution involves using the fact that Figure 3.11 implies the remainder register can be shifted either direction.)__
74/21 = 3 rem 11
74 = 000

| Iteration | Step             | Divisor | Quotient | Remainder |
| --------- | ---------------- | ------- | -------- | --------- |
| 0         | initial          | 010001  | 111100   | 000000    |
| 1         | LSL              | 010001  | 111000   | 000001    |
|           | rem=rem-div      | 010001  | 111000   | 111000    |
|           | rem<0 -> rem+div | 010001  | 111000   | 000001    |
| 2         | LSL              | 010001  | 110000   | 000011    |
|           | rem=rem-div      | 010001  | 110000   | 110010    |
|           | rem<0 -> rem+div | 010001  | 110000   | 000011    |
| 3         | LSL              | 010001  | 100000   | 000111    |
|           | rem=rem-div      | 010001  | 110000   | 110110    |
|           | rem<0 -> rem+div | 010001  | 100000   | 000111    |
| 4         | LSL              | 010001  | 000000   | 001111    |
|           | rem=rem-div      | 010001  | 000000   | 111110    |
|           | rem<0 -> rem+div | 010001  | 000000   | 001111    |
| 5         | LSL              | 010001  | 000000   | 011110    |
|           | rem=rem-div      | 010001  | 000000   | 111110    |
|           | rem<0 -> rem+div | 010001  | 000001   | 001101    |
| 6         | LSL              | 010001  | 000010   | 011010    |
|           | rem=rem-div      | 010001  | 000010   | 001001    |
|           | rem<0 -> rem+div | 010001  | 000011   | 001001    |


__3.27 IEEE 754-2008 contains a half precision that is only 16 bits wide. The leftmost bit is still the sign bit, the exponent is 5 bits wide and has a bias of 15, and the mantissa is 10 bits long. A hidden 1 is assumed. Write down the bit pattern to represent $-1.5625\times10^{-1}$ assuming this format, which uses an excess-16 format to store the exponent. No hidden 1 is used. Comment on how the range and accuracy of this 16-bit floating point format compares to the single precision IEEE 754 standard.__
$-1.5625\times10^{-1} = -.15625\times10^{0}$
in binary, it's $-0.00101\times2^0$
moving the point three to the right, you get$-1.01\times2^{-3}$
so the exponent is $-3+15=12$, and the fraction is -0.0100000000
12 = $01100$
it's negative, so leading 1
thus, the answer is _1011000100000000_
Range: The range is smaller since its exponent is only 5 bits (0–31) compared to single precision IEEE 754's 8 bit (0–255) exponent.
Accuracy: The 10 bit mantissa means the accuracy is also smaller and thus less precise.


__3.28 The Hewlett-Packard 2114, 2115, and 2116 used a format with the leftmost 16 bits being the fraction stored in two's complement format, following by another 16-bit field which had the leftmost 8 bits as an extension of the fraction (making the fraction 24 bits long), and the rightmost 8 bits representing the exponent. However, in an interesting twist, the exponent was stored in sign-magnitude format with the sign bit on the far right! Write down the bit pattern to represent $-1.5625 \times 10^{-1}$ assuming this format. No hidden 1 is used. Comment on how the range and accuracy of this 32-bit pattern compares to the single precision IEEE 754 standard.__
$-1.5625\times10^{-1} = -.15625\times10^{0} = -0.00101\times2^0=-0.101\times2^{-2}$
exp = -2, so would be 10000010 normally, but with this twist, it's 00000101
fraction by itself is 101000000000000000000000
but in two's complement (and it being negative) it would be 101100000000000000000000
thus, the answer is _10110000000000000000000000000101_
Range: The range for this format is smaller than IEEE 754 since it only has a 7 (0–127) bit exponent, because one of the bits is the sign bit, compared to IEEE 754's 8 (0–255) bit unsigned exponent.
Accuracy: The 24-bit fraction offers more precision than IEEE 754's 23-bit fraction.
