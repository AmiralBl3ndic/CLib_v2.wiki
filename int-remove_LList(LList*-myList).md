# `int remove_LList(LList* myList)`

## This function removes the active element (node) from the given linked list
***
### <u>Parameters</u>:
* <b>LList* myList</b>: pointer on the element (node) to remove from the linked list

### <u>Return value</u>
Value of the removed element (val property)
***
### <u>Example</u>:
```
LList* myList = init_LList(8); //Size = 8
myList->val = 42;

remove_LList(myList); //Returns 42, Size = 7
```