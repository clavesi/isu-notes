---
tags:
  - Notes
  - MATH4240
---
# OpenMP Case Study: Adaptive Quadrature
## Adaptive Quadrature
*Problem*: approximate
$$\int_{-2}^{4}\left[ e^{-100x^2}+\sin(x) \right]dx=\left[  \frac{\sqrt{ \pi }}{20}\operatorname{erf}(10x)-\cos(x) \right]_{-2}^{4} \approx 0.4147421694070211$$
![[adaptivequadratureeq.png]]

*Idea*: subdivide into subintervals and apply Simpson's rule on each. Use larger intervals where $f(x)$ is smoother. *Automate!*
![[adaptivequadratureeqsimpsons.png]]

*Key*: the key for any adaptive scheme is to have an accurate *error estimate*. Consider Simpson's rule on the interval $[a,b]$:
$$Q(a,b) := \frac{b-a}{6}\left[  f(a) + 4f\left( \frac{a+b}{2} \right)+f(b)  \right] \approx \int_{a}^{b}f(x)dx$$
Now consider another approximation based on splitting the integral into equal pieces
$$\int_{a}^{b}f(x)dx = \int_{a}^{c}f(x)dx+\int_{c}^b f(x)dx,\quad\text{where}\quad c= \frac{a+b}{2}$$
We apply Simpson's rule to each piece:
$$Q(a,c)+Q(c,b)\approx \int_{a}^{b}f(x)dx$$
### Error Estimation
If we assume the following error
$$Q(a,c)+Q(c,b)-\int_{a}^{b}f(x)dx=E$$
Then, because Simpson's rule is $O(h^4)$ accurate, we have that
$$Q(a,b)-\int_{a}^{b} f(x)dx \approx 16E$$
Then approximately
$$\left( Q(a,b)-\int_{a}^{b}f(x)dx \right) - \left(Q(a,c)+Q(c,b)-\int_{a}^{b}f(x)dx\right) \approx 16E - E = 15E$$
Therefore, we get the following error estimate
$$|E| \approx \frac{1}{15}|Q(a,c) + Q(c,b) - Q(a,b)|$$
### Basic Algorithm
- User provides $a,b,f(x)$ and `TOL`
- The first thing we do is compute the three Simpson's rule approximations:
$$Q(a,b),\quad Q\left( a, \frac{a+b}{2} \right),\quad Q\left( \frac{a+b}{2},b \right)$$
- We are done if
$$\frac{1}{15}|Q(a,c) + Q(c,b) - Q(a,b)| < \text{TOL}$$
- Otherwise we divide the integral into two pieces:
$$I_{\text{left}} := \int_{a}^{\frac{a+b}{2}} f(x)dx\quad \text{and}\quad I_{\text{right}} := \int_{\frac{a+b}{2}}^{b} f(x)dx$$
	For each integral, again compute 3 Simpson's rules and again test the error, this time replacing `TOL` with `0.5*TOL`.
	*Why*? If $I_{\text{left}}$ is accurate to within an error of `0.5*TOL` and $I_{\text{right}}$ is accurate to within an error of `0.5*TOL`, then the total error is less than or equal `TOL`.
- Repeat this process recursively...
#### Serial
(Code in lectures/lecture20/code folder in OneDrive)
![[adapt_quad_ser.png]]
```shell
$ adapt_int_serial.exe 1.0e^-4
 TOL =    1.000000000000000e-04
   I =    4.148140671196797e-01
 err =    7.189771265853073e-05
$ python plotf_ser.py
```

![[adapt_quad_ser2.png]]
```shell
$ adapt_int_serial.exe 1.0e^-5
 TOL =    1.000000000000000e-05
   I =    4.147426081808019e-01
 err =    4.387737806976766e-07
$ python plotf_ser.py
```

![[adapt_quad_ser3.png]]
```shell
$ adapt_int_serial.exe 1.0e^-6
 TOL =    1.000000000000000e-06
   I =    4.147421760788315e-01
 err =    6.671810270919565e-09
$ python plotf_ser.py
```
#### OpenMP v1
![[adapt_omp1_neg4.png]]
```shell
$ adapt_int_omp1.exe 1.0e^-4
 thread_count = 2
 TOL = 1.000000000000000e-04
   I = 4.148140671196799e-01
 err = 7.189771265875278e-05
$ python plotf_omp1.py
```

![[adapt_omp1_neg5.png]]
```shell
$ adapt_int_omp1.exe 1.0e^-5
 thread_count = 2
 TOL = 1.000000000000000e-05
   I = 4.147426081808019e-01
 err = 4.387737806976766e-07
$ python plotf_omp1.py
```

![[adapt_omp1_neg6.png]]
```shell
$ adapt_int_omp1.exe 1.0e^-6
 thread_count = 2
 TOL = 1.000000000000000e-06
   I = 4.147421760788315e-01
 err = 6.671810270919565e-09
$ python plotf_omp1.py
```
#### OpenMP v2 (Nested Parallelization)
![[adapt_omp2_neg5.png]]
```shell
$ adapt_int_omp2.exe 2 1.0e^-5
 thread_count = 2                                                    
 TOL =    1.000000000000000e-05
   I =    4.147426081808019e-01
 err =    4.387737806976766e-07
$ python plotf_omp2.py
```

![[adapt_omp2_neg6.png]]
```shell
$ adapt_int_omp2.exe 2 1.0e^-6
 thread_count = 2                                            
 TOL =    1.000000000000000e-06
   I =    4.147421760788315e-01
 err =    6.671810270919565e-09
$ python plotf_omp2.py
```
## Lab Assignment
