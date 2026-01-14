---
tags:
  - Notes
  - MATH4240
---
# Lecture 3
Useful things to install on your machine - Git, GCC, Python, and whatever extra dev tools (like Xcode on Mac)
## Floating Point Numbers
- What they are

- In Python, larger integers are automatically stored with more bytes. 
- Python float is 8 bytes following IEEE standard. 53 bits for mantissa and 11 for exponent, thus we can store 52 binary bits of precision, roughly 15 decimal digits of precision.
- The machine epsilon ($\epsilon_{machine}$) is the relative distance between any two consecutive numbers on the floating point number system. Therefore, simply representing a real number in f.p. produces an __round-off error__.
```python
from numpy import pi
pi          # 3.141592653589793
1000 * pi   # 3141.592653589793
pi / 1000   # 0.0031415926535897933
```
## Python
Python is an object oriented general purpose language
- Advantages
	- Can be used interactively from a  Python shell (similar to Matlab)
	- Can also write scripts to execute from Unix shell
	- Little overhead to start programming
	- Powerful modern language
	- Many modules are available for specialized work
	- Good graphics and visualization modules (e.g. Matplotlib)
	- Easy to combine with other languages (e.g. C and Fortran)
	- Open source and runs on all platforms
- Disadvantages
	- Can be slow to do certain things since it's *interpreted*, not compiled
- Additional features to improve performance
	- Use suitable modules (e.g. NumPy) for speed
	- Can easily create custom modules from compiled code written in Fortran, C, etc.
	- Can also use extensions such as Cython that makes it easier to mix Python with C code that will be compiled
	- Python is often used for high level scripts that, for example, download data from the web, run a set of experiments, etc.
Nearly everything in Python is an object of some class. The class description tells what data the object holds (attributes) and what operations (methods/functions) are defined to interact with the object. Every variable is really just a pointer to some object. You can reset it to point to some other object at will. So variables don't have a type, but the objects they currently point to do.