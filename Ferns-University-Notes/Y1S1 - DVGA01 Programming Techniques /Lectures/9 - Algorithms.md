## Algorithms
In essence, a step by step description to solve a problem. Think of a cooking recipe, a sponge cake recipe is a great algorithm on how to solve the problem of baking a sponge cake.

### Complexity
To compare how efficient an algorithm is we use the term complexity. We have two aspects of complexity, time complexity, and space complexity, which are usually tradeoffs of each other.
We usually use the big O notation for this.
$$
\begin{align}
O(n)
\end{align}
$$
Where ${}n{}$ is the number of input functions the algorithm has to work on.
```c
for (int i = 0; i < n; i++) {

}
```
This is an algorithm of ${}O(n){}$ speed, since it does one operation for each of the ${}n{}$ elements.
```c
for (int i = 0; i < n; i++) {
	for (int j = 0; i < j; j++) {
		
	}
}
```
This is an algorithm of ${}O(n^{2}){}$ speed, since it does ${}n{}$ operation for each of the ${}n{}$ elements.

So the speed ${}O(){}$ is dependent on the input elements ${}n{}$.
We will also meet algorithms of speed ${}O(\log n){}$, which tend to be tree like data structures.

### Sorting and Searching
One of the earliest uses of computers were data management, usually for businesses. Here we deal in databases, in which two common problems is needing to sort entries, and search for entries.
The fastest sorting algorithms we know have the complexity ${}O(n\log n){}$.
### Sorting
#### Insertion Sort
If we need to sort an array, the first method which comes to mind is probably something like insertion sort.
We make a new array, iterate over the original array, to find the lowest number, insert it into the new array, then we iterate over the original array again, trying to find the next lowest number. Until we've found all values in order.
#### Bubble Sort
Bubble sort works on the principle of working on a pair of numbers, comparing if the first one is larger than the second or not, if the first is larger, it switch their places. Then it goes onto the next pair of numbers, and does the operation again. After the first iteration of the array, the largest number will have ended up in the last spot, thus over the next iteration, one less number will need to be sorted, and we repeat.
Now how would this look in C?
```c
for (int n = 0; n < size; n++)
	for (int k = 0; k < size - 1; k++) {
		if (arr[k] > arr[k + 1]) {
			tmp = arr[k];
			arr[k] = arr[k + 1];
			arr[k + 1] = tmp;
		}
	}
}
```
However, this is an awful implementation, as it still loops through the known sorted numbers, let's fix that
```c
for (int n = 1; n < size; n++)
	for (int k = 0; k < size - n; k++) {
		if (arr[k] > arr[k+1]) {
			tmp = arr[k];
			arr[k] = arr[k + 1];
			arr[k + 1] = tmp;
		}
	}
}
```
There, now it skips the sorted numbers. If we wanna be extra annoying we can use XOR swap, although it will serve no difference on modern CPU architectures.
Bubble sort is rather clean to write, but might not be as clean to execute with what it compiles down to, so in modern applications it's commonly avoided.
Still, our implementation will still try to sort a sorted array, how can we avoid that?
```c
void bubblesort(int arr[], int size) {
  int tmp, swapped, n = 0;
  do {
    n++;
    swapped = 0;
    for (int k = 0; k < size - n; k++) {
      if (arr[k] > arr[k + 1]) {
        tmp = arr[k];
        arr[k] = arr[k + 1];
        arr[k + 1] = tmp;
        swapped = 1;
      }
    }
  } while (swapped);
}
```
So now we keep track if we've needed to swap any element, with a C like improvised boolean, and if not, we know the array is sorted.
Now this should be somewhere between ${}O(n){}$ if the array is sorted, and ${}O(n^{2}){}$.
### Searching
So, now we need to find elements in a list.
#### Linear Searching
In essence, we compare our query to each element in the list in order, and return the spot we find it at. This is slow, as in case the query is located at the last spot of the list, we'd need to go through all other elements first then. So this has a worst-case scenario of ${}O(n){}$, best ${}O(1){}$, and average ${}O(n/2){}$. Can we do better?
#### Binary Search
This requires a sorted list, but has the benefit of being much faster. We start by entering the list halfway through, then check the middle value, check if our query is higher or lower. If it's lower, we check again the lower half of the list, if it's higher we check the upper half of the list. Then we repeat the process of entering halfway through, of those smaller halves.
Lets say we're querying for ${}7{}$
$$
\begin{align}
\enclose{box}{1}\enclose{box}{2}\enclose{box}{3}\enclose{box}{4}\enclose{box}{5}\underbrace{ \enclose{box}{7}\enclose{box}{10}\enclose{box}{12} }_{  } \\
\underbrace{ \enclose{box}{7} }_{  }\enclose{box}{10}\enclose{box}{12} \\
\enclose{box}{7}\, \, \,\phantom{\enclose{box}{10}\enclose{box}{12}}
\end{align}
$$
Now what is this like in code?, 
```c
int low = 0;
int high = 7;
int mid = -1;
int found = 0;
while (!found && low <= high) {
	mid = (low + high)/2;
	if (arr[mid] == key)
		found = 1;
	else if (arr[mid] < key)
		low = mid + 1;
	else
		high = mid - 1;
}
```
Now when it's done, `{c} mid` is our sought index. Now let's generalise this into a function.
```c
int binarysearch(int *arr, int size, int key) {
	int low = 0;
	int high = size - 1;
	int mid = -1;
	int found = 0;
	while (!found && low <= high) {
		mid = (low + high)/2;
		if (arr[mid] == key)
			found = 1;
		else if (arr[mid] < key)
			low = mid + 1;
		else
			high = mid - 1;
	}
	if (found)
		return mid;
	else 
		return -1;
}
```

> [!FAQ] Why do we use `i`, `j`, `k`, `l`, `n` for iterators?
> This comes from FORTRAN, which decided the type of a variable based on its first letter, and `i`, `j`, `k`, `l`, `n` were reserved as integers. Also they're short to type
