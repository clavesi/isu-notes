---
tags:
  - Notes
  - MATH4240
---
# More Arrays, Switch Statements, and Intro to Pointers
## `while` statement
```c
int main() {
	// Where is the grand prize?
	srand( time(NULL) );
	int prize = rand() % 3;
	int notprize1 = (prize+1)%3;
	int notprize2 = (prize+2)%3;
	
	// Ask contestant to pick a door
	printf ("\n");
	printf (" =-=-=-=-=-=-=-=-=-=-=-=-=-\n");
	printf (" ** Monty Hall Simulator **\n");
	printf (" =-=-=-=-=-=-=-=-=-=-=-=-=-\n");
	printf ("\n");
	
	int pick = -1;
	while (pick < 0 || pick > 2) {
		printf(" Pick a door (0, 1, or 2): );
		scanf("%d", &pick);
	}
	printf("\n You entered: %d\n", pick);
	
	// Tell contestant about another door
	int other;
	int other_other;
	printf("\n Interesting choice...\n");
	if (pick == prize) {
		int ss = rand()%2;
		if (ss==0) {
			other = notprize1;
			other_other = notprize2;
		} else {
			other = notprize2;
			other_other = notprize1;
		}
	} else {
		other_other = prize;
		if (pick == notprize1) { other = notprize2; }
		else { other = notprize1; }
	}
	
	printf("\n I can tell you for sure that the prize is not behind door: %i\n", 2 other);
	
	// Ask if they want to change
	int change = -1;
	while (change != 0 && change != 1)
	{
		printf("\n Stay with Door %i (press 0) or switch to Door %i (press 1): ", pick, other_other);
		scanf("%d", &change);
	}
	
	int final_pick;
	if (change == 0)
	{
		final_pick = pick;
		printf("\n You stayed with Door %i\n ",final_pick);
	} else
	{
		final_pick = other_other ;
		printf("\n You switched to Door %i\n ",final_pick );
	}
	
	// Check answer
	if ( final_pick == prize) { printf("\n *** WINNER ***\n\n"); }
	else { printf("\n --- LOSER ---\n\n"); }
	printf(" The prize was behind Door %i\n\n",prize);
	
	return 0;
}
```
## Arrays in Functions
Long ass example just to say arrays are passed by reference.
## Switch statements
Consider a $N^{th}$ degree polynomial:
$$p_{n}(x)=a_{0}+a_{1}x+a_{2}x^2+\dots+a_{n}x^n$$
We can write this
$$
p_{n}(x) = \sum_{i=0}^{n}a_{i}e\psi_{i}(x),\qquad \psi_{i}(x)\in \{ 1,x,x^2,\dots,x^n \}
$$
where $\psi_{i}$ is the $i^{th}$ degree monomial. Therefore, we view $\psi_{i}$ for $i=0,1,\dots,n$ as a **basis** for polynomials of degree $n$.

In order to evaluate the polynomial at some point $x=a$, we must first evaluate each $\psi_{i}$ at $x=a$ and sum from $i=0,\dots,n$.

It turns out that a better basis than monomials are the **Legendre polynomials**:
$$
\phi_{i}(x)\in \left\{ 1,\ \sqrt{3}x,\ \frac{\sqrt{5}}{2}(3x^2-1),\ \frac{\sqrt{ 7 }}{2}(5x^3-3x),\ \frac{1}{8}(105x^4-90x^2+9),\ \dots \right\}
$$
Then
$$p_{n}(x)=\sum_{i=0}^{n}b_{i}\phi_{i}(x)$$

Check lecture/lab folder for C/Python code for this, which shows the following cascading switch statement:
```c
// Cascading switch statement
for (int i=0; i< NumPts; i++) {
	const double a = x[i]; double phi; y[i] = b[0];
	switch (N) {
		case 4:
			phi = 0.125*(105* pow(a ,4) -90* pow(a ,2) +9);
			y[i] += b[4]* phi;
		case 3:
			phi = 0.5* sqrt (7.0) *(5.0* pow(a ,3) -3.0*a);
			y[i] += b[3]* phi;
		case 2:
			phi = 0.5* sqrt (5.0) *(3.0* pow(a ,2) -1.0);
			y[i] += b[2]* phi;
		case 1:
			phi = sqrt (3.0)*a;
			y[i] += b[1]* phi;
			break;
		case 0:
			break;
		default :
			printf ("\n Error \n."); exit (1);
	}
}
```
## Intro to Pointers
Every declared variable in C is stored somewhere in memory. You can use the `&` operator to obtain the _memory address_ of that variable.
```c
int main() {
	int var1;
	char var2[10];
	
	printf("Address of var1: %p\n", &var1);
	printf("Address of var2: %p\n", &var2);
	
	return 0;
}
```

A **pointer** is a variable whose value is the address of another variable, i.e. direct address of the memory location.
```c
int main() {
	int var = -11;
	int *ip;
	ip = &var;
	
	printf("Address of var variable: %p\n", &var);
	printf("Address stroed in ip variable: %p\n", ip);
	printf("Value of *ip variable: %d\n", *ip); // -11
	
	return 0;
}
```

A **null pointer** is a special pointer value that is known not to point anywhere. What this means is that n o other valid pointer, to any other variable or array cell or anything else, will ever compare to a null pointer.
```c
int main() {
	int *ptr = NULL;
	printf("The value of ptr is: 5p\n", ptr); // 0x0
	
	return 0;
}
```

Pointers allow you to pass ints/floats/chars by reference, instead of by value like default
```c
int main() {
	int a = 2;
	int b = -5;
	
	printf("\n Before function call :\n");
	printf("%3i %3i \n",a,b);
	
	void somefunc(int* a, int* b);
	somefunc(&a,&b);
	
	printf("\n After function call :\n");
	printf("%3i %3i \n\n",a,b);
}
	
void somefunc (int* a, int* b) {
	*a = -7;
	*b = 11;
	
	printf("\n During function call :\n");
	printf("%3i %3i \n" ,*a,*b)
}
```
To change the value that the pointer is pointing to, you need to **dereference** the pointer and then treat it as a regular variable: That's why `somefunc` essentially does
```c
// Since (int* a, int* b)
*(*a) = -7;
*(*b) = 11;
```