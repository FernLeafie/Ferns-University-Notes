## Files
Variables disappear when the programs shut down. Files are used for permanent storage of data, usually stored on external devices, these are handled by the filesystem in how they're stored.
- There are two kinds of files, binary files, or text files.
- Files are ended with an EOF sequence marker
  The EOF (End Of File) marker is different and depends on the filesystem.

A file is a collection of data sharing a filename, on a filesystem. We in most cases don't need to care about which specific filesystem the computer we're using uses, as the operating system abstracts it for us.

There are two usual ways of accessing data: sequential access, or random access.
C sees a file as a sequence of bytes, a stream, that ends in an EOF marker.
```
|0|1|2|3|4|5|6| ... |n-1|n|EOF|
```
When a file is opened, it gets associated with a stream.
Three streams are open by default when a C program is started.
1. `stdin`
2. `stdout`
3. `stderr`

When we read a file, we use a file pointer, which is a pointer to the file we're reading.
- It starts at position 0
- When reading or writing to or from the file, it is automatically incremented
  (Unless we wanna do things manually).

The steps to open a file in C
- Create a file pointer
- Open the file
	- Connect the file pointer to the physical file
	- Declare if the file should be read or writable, for the sake of permissions
- Check if the file could be opened
- Read or write to the file
- Close the file
  Not closing the file will lead to memory leaks

The `stdio.h` library contains the file management functions:
- `{c} fopen(*path, *mode);`: open a file
- `{c} fprintf(*stream, *fmt);`: write text
- `{c} fwrite(*ptr, size, n, *stream);`: write object
- `{c} fscanf(*stream, *fmt, ...);`: read text
- `{c} fread(*ptr, size, n, *stream);`: read object
- `{c} fclose(*stream);`: close a file

### Open a File
```c
FILE * f;
f = fopen("file.txt", "r");
```
The mode parameter here has many possible values:
- `"r"`: open a file for reading (text)
- `"w"`: open a file for writing (text)
- `"rb"`: open a file for reading (binary)
- `"wb"`: open a file for writing (binary)
- `"a"`: open for writing, append to end of file
These can also be combined if both reading and writing is desired.
This is for the system to know what we desire to do with the file, to check it against our permissions of the file, that's why it's similar to the Unix permission system
### Checking If a File Could Be Opened
If `{c} fopen()` fails, it returns a `nullptr`, so we should check for that.
If we don't check for this, we can attempt to write to the `nullptr`, which would result in a segfault
```c
File * f;
f = fopen("", "");
```
#### Reading and Writing
The easiest way of writing to a file is done with `{c} fprintf()`, which works just like `{c} printf()`, except it takes a file pointer before the formatting string.
```c
FILE * f;
f = fopen("file.txt", "w");
fprintf(f, "%d %f", 10, 15.0);
```
Reading from a file can be done with `{c} fscanf()` which works similar.
```c
int a;
float b;
FILE * f;
f = fopen("file.txt", "r");
fscanf(f, "%d %f", &a, &b);
```
### EOF
The function `{c} fscanf()` returns EOF if the file is over. We don't have to keep track of what our filesystems EOF symbol is, as it can be represented as `{c} EOF` in c
```c
int list[10];
int read, i = 0;
f = fopen("file.txt", "r");
do {
	read = fscanf(f, "%d", &list[i++]);
} while (read != EOF);
```

### Alternatives
We can also read other files with `{c} fgets()`, if we specify the file with our file pointer instead of `{c} stdin`
### Closing a File
When done with a file, it's important to always close it, which is done with `{c} fclose(f)`
```c
int a;
float b;
FILE * f;
f = fopen("file.dat", "rb");
fread(&a, sizeof(a), 1, f);
fread(&b, sizeof(b), 1, f);

fclose(f);
```

Why do we have to close a file?
The FILE datatype is a pointer to a large list of all files currently opened in the computer, with the file pointer to the actual file. If we do not close the file, the operating system still think's it's opened in the program, it's taking up resources, and might disallow other operations to the file, or partition it's on, in short problems.
### Binary Files
It's also possible to read and write objects directly to files.
We use `{c} fwrite()` to write to it 
```c
int a = 100;
float b = 42.0;
FILE * f;
f = fopen("file.dat", "wb");
fwrite(&a, sizeof(a), 1, f);
fwrite(&b, sizeof(b), 1, f);
```
And we use `{c} fread()` to read from it 
```c
int a;
float b;
FILE * f;
f = fopen("file.dat", "wb");
fread(&a, sizeof(a), 1, f);
fread(&b, sizeof(b), 1, f);
```
So binary files have the benefit of being able to store data structures onto the disk easier, as they're most of the cases represented exactly in the file as they were in the memory.
This makes them really fitting for storing our custom structs, as we don't have to figure out how to represent them in text.
```c
#include <stdio.h>
typedef struct {
	char name[50];
	char type[50];
}pet;

typedef struct {
	char name[50];
	int age;
	pet pet;
}person;

void readp(person p[]) {
	FILE * fileptr;
	int pos = 0;
	fileptr = fopen("./z_petfile.dat", "rb");
	while(fread(&p[pos], sizeof(person), 1, fileptr)){
		pos++
	}
	fclose(fileptr);
}
```
This while loop works as `{c} fread()` returns a `0` when at the end of the file.

### Direct Access
`{c} int fseek(FILE *stream, long int offset, int whence);`
- Moves the file pointer to the position in the file specified by `offset` and `whence`
- `offset` denotes the position as a number of bytes from whence
	- Can be negative
- `whence` denotes the point of origin to calculate the position from
	- `SEEK_SET` - start of the vile
	- `SEEK_CUR` - current position in the file of the vile
	- `SEEK_END` - end of the vile

`{c} long ftell(FILE *stream);` returns the position of the file pointer.