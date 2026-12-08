So far we've only worked with variables holding a single value, or a list of the same values. But say we want to represent a person, a person has lots of differing properties, say we wanna represent their name, age, and length.
We could represent these as different variables:
```c
char name1[10];
char name2[10];
int age1;
int age2;
```
But that is bulky, and messy, and there's nothing tying the different properties of each person together, we might accidentally associate `age2` with `name1`.
`int`, `float` and `char` are called primitive data types. To represent a set of data with multiple data types, we need composite data types.
### Structs
A structure of multiple fields of data, which can be accessed separately.
```c
struct person {
	char name[32];
	int age;
	float height;
};
```
```c
struct point {
	int x;
	int y;
};
```
We create a predefined struct by specifying the keyword `{c} struct`, and then the name of our struct.
```c
struct person johan;
```
This declares a person variable named `johan`

To access the fields of a struct, we use a `.` and then the name of the field.
```c
int main() {
	struct person johan;
	johan.age = 25;
	gohan.height = 184.5;
}
```
Unless you're passing the struct to a custom function made to handle whole structs, you need to access separate fields when doing operations to the struct, and not the whole struct.

When declaring a struct you can fill multiple fields at once, with the same syntax as used in arrays
```c
struct person lily = {"lily", 18, 187.0};
```

Structs can be combined with other data structures, and themselves, so you can have a struct containing another struct (this is called nesting), or an array of a struct type.
```c
struct person customers[10];
```
```c
struct person {
	char name[32];
	int age;
	float height;
};
struct store {
	struct person customer[50];
	struct person staff[10];
	struct person boss;
	char name[32];
};
```
To access the field of a nested struct, we just need to use multiple dots, to enter the field of the struct, and then the field of that struct.
```c
struct store stores[50];
strcpy(stores[0].name, "Cat maid cafe");
strcpy(stores[0].staff[0].name, "June");
```
#### Pointers
To access the field of a struct which you have a pointer to, you instead need the arrow notation.
```c
int main() {
	struct person james;
	// new pointer to person
	struct person * ptr;
	// point to james
	ptr = &james;
	ptr->age = 30;
	ptr->height = 1.64;
	strcpy(ptr->name, "james");
}
```
This is equivalent to `{c} (*ptr).field` in the star notation, both work. But this was seen as annoying to write. So these are the same:
```c
(*ptr).name;
ptr->name;
```
### Type Definitions
Sometimes it can be annoying to write long types, and harm readability, then we can define our own types.
```c
unsigned long int filesize;
// or we can do
typedef unsigned long int size_t;
size_t filesize;
```
This is also useful for showing what the datatype will be used for, for example the `time_t` type in libc.

This also works with structs! In case we don't wanna write the keyword struct too many times.
```c
typedef struct person person_t;

int main() {
	person_t johan;
	johan.age = 25;
}
```
We can also do this all in one
```c
typedef struct {
	char name[32];
	int age;
	float height;
} person;
```
This is a type definition with an anonymous struct (a nameless struct), and is equivalent, but shorter than, the equivalent non anonymous struct:
```c
typedef struct person {
	char name[32];
	int age;
	float height;
} person_t;
```

> [!NOTE]
> It seems like praxis to name custom data types as something ending in `_t`
### Strcpy
Copying strings
```c
#include <string.h>
int main() {
	char string1[10];
	char string2[10] = "test";
	// v this is not valid
	string1 = string2;
	// since a string is a constant pointer, which we cannot change the location of
	// sincce it's a constant
	
	// Instead we have to go through and look at the contents of each char in the string
	// and copy it over to the other one
	strcpy(string,string2);
	// strcpy does exactly this
}
```

```c
int main() {
	char *string1;
	char *string2 = "test";
	
	string1 = string2;
	// this will compile, but at runtime will run into a bus error, or SIGSEGV
}
```

