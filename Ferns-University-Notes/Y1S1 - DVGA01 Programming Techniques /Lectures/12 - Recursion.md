## Recursion
Whatever you do, do not write recursion, it's a pain to read, and easy to make loop forever by accident, and can cause stack smashing. Recursion is a great way of making simple problems seem hard.
However, this course thinks it's important to know about. A recursive function is a function that calls itself when solving a problem.
It builds up a stack of calls to itself, until one at the bottom resolves with a base case, and all the function calls collapse with it to the initial calling.
```c
int x = 0;      // init
while (x > n) { // condition
	x = x + 1;    // incrementation
}
```
This can be likened to the maths expression ${}x_{n}=x_{n-1}+1{}$, with the base case ${}x=0{}$. To make this recursion, we have to break down the problem into a smaller step.
```c
int sum(int x) {
	if (x == 0) // or !x if we wanna be annoying
		return 0; // base case, reached at the bottom
	else
		return x + sum(x - 1); // incrementation statement, the expression
}
```
If we call
```c
n = sum(3);
```
Then the process should look somewhat like this.
![[12 - Recursion 2026-12-14 10.55.01.excalidraw]]
Very complex and unreadable way of solving an otherwise rather simple problem.

### Examples
#### Fibonacci
For a more complex example, the Fibonacci series can be done with:
- The base case
  `{c} fibonacci(0) = 0`
  `{c} fibonacci(1) = 1`
- Recursive step
  `{c} fibonacci(n) = fibonacci(n - 1) + fibonacci(n - 2)`
We need two base cases in this case since the recursive expression depends on two prior ones.
(In the Fibonacci series the next number is the sum of the two previous numbers).

```c
int fibonacchi(int) {
	if (n == 0 || n == 1)
		return n;
	else
		return fibonacci(n - 1) + fibonacci(n - 2);
}
```
The call stack in this case will grow like a tree structure, so if we call:
```c
n = fibonacci(3);
```
![[12 - Recursion 2026-12-14 11.21.27.excalidraw]]
Here we can see that the 4th number in the Fibonacci series is 2.

#### Multiplication with 5
Multiplication is just a whole lot of sums.
```
5 * 1 = 5
5 * 2 = 5 + 5
5 * 3 = 5 + 5 + 5
5 * 4 = 5 + 5 + 5 + 5
5 * 5 = 5 + 5 + 5 + 5 +5
```
Base case: `{c} mult(0) -> 0`
Recursion: `{c} mult(n) = 5 + mult(n-1)`
```c
int mult (int n) {
	if (n == 0);
		return 0;
	else
		return 5 + mult(n - 1);
}
```

> [!NOTE]
> The lecturer showcases this with the base case `{c} mult(1) -> 5` but that results in multiplication by 0 not being possible.

#### Reimplementing All Multiplication
Because we love screwing over processor optimisations.
```c
mult(int a, int b) {
	if (a == 0)
		return 0;
	else
		return b + mult(a - 1, b);
}
```

#### String Length
```c
int mystrlen(char * s) {
	if (*s == '\0')
		return 0;
	else
		return 1 + mystrlen(s + 1);
}
```
We increment til we find the end, then add one for each function call, returning the total length in the end.
### Tail Recursion
Tail recursion is recursive functions where the return statement of the function is the next function after the call to the function itself.
This means the call stack collapses really quickly after the base case  is reached.

### Binary Search
Binary search is somewhat easy to implement as a recursive function, as it does the exact same operation on a lower scope whenever it fails to find the query, so we can make it call itself whenever that happens.
```c
int binarySearch(int *a, int startPos, int endPos, int key) {
	int mid = (startPos + endPos) / 2;
	if (startPos > endPos)
		return -1; // error case
	else if (a[mid] == key)
		return mid; // success case
	else if (a[mid] < key)
		return binarySearch(a, mid + 1, endPos, key);
	else
		return binarySearch(a, startPos, mid - 1, key);
}
```

### Final Comments
- All recursive problems can be solved iteratively, and vise versa
- Recursion is used when the problem can easily be formulated recursively
- Recursive solution are more memory intensive than iterative solutions
  As every new function call leads to more variable allocation, which can in some cases easily lead to stack smashing.
- Recursive solutions are often slower than iterative solutions.

In functional programming languages, loops and iteration are replaced with recursion.