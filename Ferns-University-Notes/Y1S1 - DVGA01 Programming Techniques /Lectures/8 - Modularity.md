To reduce the clutter we have in a singular file, we can not only break out functions, but break out those functions out of our files into separate files.
But once we've broken out functions into a separate file, we need to make our original file aware of them again.
So now we need a header file, denoted with `.h`, header files aren't that special (I don't think?), but we use them in a different manner, instead of filling them with our function definitions, we only fill them with our function declarations, or prototypes.

```c
int double(int param);
```
This again comes back to the weird aspect of C that it only reads files from top to bottom, and we need to make it aware of function declarations before we use them.
Now we can include the file from our original file, with
```c
#include "myMath.h"
```
Here we use quotes instead of `<>`, as a quoted string looks within the current directory, and `<>` looks within the standard library of the system.

However, if we build this as is. We still only have the function declarations, and our compiler will fail as it can't find the function definitions.

So we build the other C file as object code with `-c <path>`. `-c` makes the C compiler only run the preprocessor, compiler, and assembler. Then include it in the linking of our final compilation with `-ln <path.o>`

*Cue professor struggling*
*Bro you overwrote the file*
*Mac users:*
This was so fuzzy, not easy for note taking.

A compiler isn't one homogeneous process, but split up into multiple steps
- Preprocessor
  Follows preprocessor instructions, and does text based operations on the source code
- Compiler
  Compiles the source code downs into object code, or a binary, for the computer to run.
- Linker
  Links together multiple object files, programming libraries, and so forth into an executable program.
  It's likely we can't run the program before we join all our separate object files together. Vital in mutli-programming language projects, where each language outputs object files, that are then linked together.

### Preprocessor
Takes `#` commands, such as `{c} #include` for files, or `{c} #define` for constants or macros.
`{c} #define` is useful for readability and edit-ability, as we only have one spot where we need to edit a value.
We can make macros to simplify things we're writing, and as opposed to functions, they're expanded into their full time every time they're called. Thanks to the preprocessor.
```c
#define printInt(a) printf("%d", a)
```
There are conditional preprocessor directives
```c
#ifdef DEBUG
	#define debug_msg(msg) {fprintf(stderr, "%s\n", msg)
#else
	#define debug_msg(msg)
#endif
```

### Make
To simplify our writing of object files and linking, we can employ build helper programs, such as Make.
```makefile
reverse_string: main.o stack.o
	gcc -o reverse_string main.o stack.o

main.o: main.c
	gcc -c main.c
	
# target: dependancies
stack.o: stack.c stack.h
	gcc -c stack.c
# command to run

clean:
	-rm reverse_string main.o stack.o
```

> [!WARNING] Easy pitfall
> make files require tab indentation

This is not too important for this course, but is good to be aware of in case programmes get too complex.
We can specify the make file to make with `-f <name>`, `-n` is a dry run, printing the commands without running them, and `-k` keeps running even though an individual command failed.
Make has the variables `$<` and `$^`, where `$^` is a shorthand for all the dependencies, and `$<` evaluates to the first dependency.

Make will only rebuild a project if changes have been made, and if changes have been made, it only rebuilds steps defendant on what's changed.

### Lab 2
Requirements:
- No global variables
- No magic numbers
  Numbers used should be extracted into constants with `{c} #define` with a label.
- Functions shouldn't be too long
  So their purpose is easily understood.
  If a function is too long, break it down into further functions.

#### Random Numbers.
Include the libraries `stdlib.h` and `time.h`
```c
#include <stdlib.h>
#include <time.h>
```
Start the random number generator with a seed.
```c
srand(time(NULL));
```
Only initiate the random number generator once, logically in the `main` method.
Then retrieve the numbers with `rand()`
```c
int num = rand();
```
This gives an integer between 0 and 32768. If we want to limit our random value, we can use modulo on it.
This random value isn't too good, but will serve our purposes fine.

#### Math
If we want more complex mathematical operations or constants, we can use `<math.h>`. However, this isn't included by default, so we need to tell the compiler to link it with `-lm`.

#### Menus
There are different types of interfaces
- CLI - Command Line Interface
  Simple command based interactions, such as clang or GCC, or your shell.
- TUI - Text User Interface
  Text based UI, interfaces drawn entirely through text characters, but made to be interacted with more graphically, such as vim, htop.
- GUI - Graphical User Interface
  Graphical programs, drawing pixels one at a time, such as Firefox.

#### New Functions
- `{c} fgets(char * s, int size, FILE *stream)`
	- From the library `stdio.h`, reads in a specific number of symbols.
	- `FILE` is a new datatype, which is a file.
- `{c} isdigit(char c)`
	- For checking if an ASCII input is a number.

As Unix sees most things as files, we can use `fgets` to read input just as well to read keyboard input, we just specify the file `stdin`.
Unix has three files like this,
- `stdin` - terminal input
- `stdout` - terminal output
- `stderr` - terminal output, but not passed down pipes, used for errors

Some more simple checker functions:
- `{c} int isalpha(char c)` - returns 1 if c is a letter.
- `{c} int isalnum(char c)` - returns 1 if c is a letter or number.
- `{c} int isupper(char c)` - returns 1 if c is uppercase.
- `{c} int islower(char c)` - returns 1 if c is lowercase.
- `{c} int atoi(char * c)` - numerical ASCII string to integer.