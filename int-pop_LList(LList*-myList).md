# `int pop_LList(LList* myList)`

## This function removes the last element (node) of the given linked list
***
### <u>Parameters</u>:
* <b>LList* myList</b>: pointer on any element (node) of the linked list

### <u>Return value</u>
Value of the last node of the linked list
***
### <u>Example</u>:
```
LList* myList = init_LList(1); //Size = 1
int popped;

myList->val = 42;
popped = pop_LList(myList); //Size = 0,, popped = 42
```