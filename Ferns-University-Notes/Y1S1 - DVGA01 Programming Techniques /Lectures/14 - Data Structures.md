Input flags can be read as input parameters to the `{c} main()` function, where `argc` is the number of arguments, and `argv` is an array of the different arguments as strings. Each argument is one of the words the program was called with from the shell, separated by spaces.
```c
int main(int argc, char *argv[]) {
	int count;
	printf("This program was called with \"%s\".\n", argv[0]);
	if (argc > 1) {
		for(count = 1; count < argc; count++) {
			printf("argv[%d] = %s\n", count, argv[count]);
		}
	} else {
		printf("The command had no other arguments.\n")
	}
	return 0;
}
```

## Data Structures
In data structures each element often contains a value, and then a pointer to the next element in the list, or a null pointer if it's at the end of a chain. In tree data structures, the elements instead contain multiple pointers to the child elements.
- Linked list
  ![[14 - Data Structures 2026-12-15 10.55.14.excalidraw | centre]]
  Has a concept on order, where one element follows another
- Stack
  ![[14 - Data Structures 2026-12-15 10.57.22.excalidraw | centre]]
  We can only add and remove things from the top of the stack, like a stack of plates.
  This is called a last in first out data structure
- Queue
  ![[14 - Data Structures 2026-12-15 10.58.48.excalidraw | centre]]
  Elements are added in one end, and removed in the other, this is a first in first out data structure.
- Tree
  ![[14 - Data Structures 2026-12-15 11.00.51.excalidraw | centre]]


### Linked List
![[14 - Data Structures 2026-12-15 11.18.23.excalidraw | centre]]
Our list logically has an entry point, in this case called head.
We need a couple of functions to manipulate our list, `{c} create(5)` can create a list, by allocating space for a node, and pointing a pointer to it, filling the nodes value with 5.
![[14 - Data Structures 2026-12-15 11.24.39.excalidraw | centre]]
It's easier to add elements to the front of the list, as we won't have to go through all the pointers to find the last node.
When adding a node we allocate a new one, point it at our next node, then repoint the head to point at that node. It's important we point the node to the previous node before we point head to the new node, otherwise we lose the information about the location of the next node. So `{c} add(3)` would prepend to the list.
![[14 - Data Structures 2026-12-15 11.27.39.excalidraw | centre]]
Removing a node can either come in the form of giving the nodes play pretend indexes, or finding nodes by their value.
We then get a temporary variable pointer to the element we wanna clear, point the previous elements pointer at the next pointer. Then free the temporary pointer to the element to clear. For example, `{c} remove(5)`
![[14 - Data Structures 2026-12-15 11.31.38.excalidraw]]

```c
typedef struct elem elem;
struct elem {
	int value;
	elem* next;
}

// or
typedef struct elem {
	int value;
	// we need the struct keyword since it isnt a datatype before typedef has finished
	struct elem* next;
} elem;
```

Example of helper functions for interacting with linked lists
```c
elem *createList(elem *cur, int value) {
  cur = (elem *)malloc(sizeof(elem));
  cur->next = NULL;
  cur->value = value;
  return cur;
}

// this searches for the end, and appends the element to the end
void add(elem *head, int value) {
  elem *cur, *prev = head;
  cur = (elem *)malloc(sizeof(elem));
  cur->next = NULL;
  while (prev->next != NULL)
    prev = prev->next;
  prev->next = cur;
  cur->value = value;
}

// Removes the first element after head
elem *removeHead(elem *head) {
  elem *tmp = head;
  head = head->next;
  free(tmp);
  return head;
}

void removeNext(elem *prev) {
  elem *tmp = NULL;
  // check if we're not at the end
  if (!(prev->next == NULL)) {
    tmp = prev->next;
    prev->next = prev->next->next;
    free(tmp);
  }
}

elem *find(elem *head, int value) {
  elem *cur = head;
  while (cur != NULL) {
    if (cur->value == value)
      return cur;
    cur = cur->next;
  }
  return NULL;
}

elem *findPrev(elem *head, int value) {
  elem *cur = head->next;
  elem *prev = head;
  if (cur == NULL)
    return (elem *)(-1);
  while (cur->next != NULL) {
    if (cur->value == value)
      return prev;
    prev = cur;
    cur = cur->next;
  }
  return cur->value == value ? prev : NULL;
}

elem *removeValue(elem *head, int value) {
  elem *prev = findPrev(head, value);
  if (prev != NULL) {
    if (prev == (elem *)(-1))
      return removeHead(head);
    else
      removeNext(prev);
  }
  return head;
}
```