# `int getPos_LList(LList* myList)`

## This function returns the subscript (index) of the given element (node) in the linked list
***
### <u>Parameters</u>:
*  <b>LList* myList</b>: pointer on the element (node) of the linked list


### <u>Return values</u>:
Subscript (index) of the given element (node) in the linked list
***
### <u>Example</u>:
```
LList* myList = init_LList(8);

getPos_LList(myList); //Returns 0

next_LList(myList);

getPos_LList(myList); //Returns 1

```