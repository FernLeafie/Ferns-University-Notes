## Memory
![[13 - Memory Management 2026-12-08 11.20.28.excalidraw]]
- Text
  Our programme code, to which the instruction pointer points. Called Text in Unix.
- Data
  Static or global variables
- Stack
  A first in last out data structure of variables allocated within the program.
  So parameters passed to a function, and ones declared within its scope. Once the function is over, the data gets removed from the bottom, so it builds downward. At the top, the `{c} main()` function lives
- Heap
  Memory for us to play with, allocated by specific functions, grows upward
Honestly just read The Rust Programming Language, it explains this pretty well, although specifically for rust's usage.

The heap contains dynamically allocated memory
- Done via the library `{c} stdlib.h`
- `{c} void *malloc(int size)`
  Allocates `size` bytes of memory
  Returns a void pointer to that spot of memory
- `{c} void *calloc(int memb, int size)`
  allocates and initialises `{c} memb * size` byes of memory
- `{c} void *realloc(void *prt, int size)`
  Reallocates `ptr` to `size` bytes memory
- `{c} void free(void *ptr)`
  Deallocates `ptr`
  It's important to free our memory when we're done, just as it's important to close a file.

`{c} void *malloc(size_t size)`
- Allocates `size` bytes in memory and returns a pointer to it.
- The memory isn't initialised and just like the rest of C, just contains whatever information was there before.
```c
char *str;
str = (char *) malloc(15);
strcpy(str, "meow");
```

`{c} sizeof(...)` gives the size in bytes of a datatype, useful for allocating memory
```c
int main() {
	char * text;
	text = (char *) malloc(16 * sizeof(char)); // allocates the size of 16 chars
	strcpy(text, "Jane");
}
```

Difference in string notations
`{c} char *p` declares a pointer, but doesn't allocate a usable memory area where the pointer points.
`{c} char p[10]` declares a pointer, and allocates a memory area of the wanted size.

### Coding Rules
Safety is really important in C.
C is one of the fastest languages, mostly because it's so close to how a machine thinks, with the same lack of guard rails, the difference from raw assembly is relatively low. Thus, there are almost no guardrails, and instead of the language giving you some sense of safety, you're expected to write the program to be safe yourself.
- Rule 1
  Every pointer allocated with `{c} malloc()` has to be deallocated with `{c} free()`. Other we get memory leaks
  Do not use a pointer after it has been deallocated.
- Rule 2
  Dynamically allocated memory is only allowed to be used after `{c} malloc()`, and before `{c} free()`.
  A pointer used before it's allocated is called a wild pointer.
  A pointer used after it's freed is called a dangling pointer.
	  A dangling pointer can still access memory, in the best case scenario we get a bus error, or segfault, in the worst case scenario, we get undefined behaviour.
- Rule 3
  Never `{c} free()` an already deallocated variable, this is otherwise called a double free, and the behaviour of this is undefined.
- Rule 4
  You should check that `{c} malloc()` successfully allocated memory.
  If it failed to allocate, the pointer should return `{c} NULL`.
- Rule 5
  Do not write or read memory you haven't allocated. Most commonly outside the allocated size of a vector or string. This is called a buffer overflow error, and leads to security risks

Breaking against these rules can do nothing, or result in memory leaks, security vulnerabilities, or unexpected or undefined behaviour. [Wikipedia: Undefined Behaviour](https://en.wikipedia.org/wiki/Undefined_behavior)
Or you could just use Rust instead.