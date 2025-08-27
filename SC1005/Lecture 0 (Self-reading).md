### 2a_Number Systems.pdf

- Learning about binary, octal, hexadecimal systems and how to convert between them
- Using the remainders after repeated division of the integers
- Using the integers after repeated divisions of the fractions

### Base conversion methods

- For bases that are multiples of 2 (Hex, octal, etc), use the **binary separation method**
	- e.g. base 16 -> 2 -> 8. thus (EA)16 -> 1110 1010 -> 011 101 010 -> (352)8
- For other bases, **convert to decimal** using positional weights before converting to other bases using **continuous division **method.
	- e.g. base 7 -> 10 -> 8, thus (56)7 -> 5 * 7 + 6 -> 41 -> (51)8


### Error detection

- Must agreee on:
	1. Type of parity (odd or even parity)
	2. Position of parity bit

Odd parity: ***1***1000001 <--- Parity bit is added to make the **total number of "1"s odd**)
Even parity: ***0***1000001 <--- Number of "1"s is made to be even, **inclusive of parity bit**

> Please note the weaknesses of such systems
> 	e.g. Unable to detect even numbers of bit flips


### Data transmission

> Understand the purpose of **Gray code** instead of binary + Situations where it is needed

> [!tip] We are NOT learning how to use Gray code