---
tags:
  - Notes
  - MATH4240
---
# Lecture 06
## "Main" Program
Python modules often end with a section that looks like:
```python
if __name__ == "__main__":
	# some code
```
This code is **not** executed if the file is imported as a module, only if it's run as a script, e.g. by
- Unix command line
```shell
$ python3 filename.py
```
- Inside Python
```python
execfile("filename.py")            # python 2
exec(open("filename.py").read())   # python 3
```
## Simple File I/O
Writing to a file
```python
def generate_input_file():
	"""
	This function creates a file called input.data. 
	This file will have a random number of floats each of 
	which is a random number between 0.0 and 1000.0.
	"""
	
	import random as rand
	kmax = rand.randint(1,1000)
	
	fid = open("input.data", "w")
	for k in range(0,kmax):
		value = rand.uniform(0.0, 1000.0)
		fid.write("%12.6e" % value)
		fid.write("\n")
	fid.close()

if __name== "__main__":
	generate_input_file()
```

Reading a file and storing as NumPy array
```python
def read_input_file():
	"""
	This function reads the file "input.data" and stores
	the results in the NumPy array A.
	"""
	
	# First, figure out how many floats there are
	fid = open("input.data", "r")
	kmax = 0
	while True:
			line = fid.findline()
			if not line: 
				break
			kmax = kmax+1
	fid.close()
	
	import numpy as np
	import string as str
	
	# Second, read-in all the floats
	A = np.zeros(kmax, dtype=float)
	fid = open("input.data", "r")
	for k in range(0,kmax):
		linestring = fid.readline()
		linelist   = lnestring.split()
		A[k]       = np.float(linelist[0])
	fid.close()
	
	# Third, return the result
	return A
	
if __name__ == "__main__":
	A = read_input_file()
	print(A.shape[0])
```

## Matplotlib Demo
```python

```