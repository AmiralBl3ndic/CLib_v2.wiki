# `void setValue_any_LList(LList* myList, const unsigned int index, const int value)`

## Sets the value of the specified element (node) of the LList by its subscript (index)

***

### <u>Parameters</u>:
* <b>LList* myList</b>: pointer on any element of the LList
* <b>const unsigned int index</b>: index in the LList of the element (node) to modify
* <b>const int value</b>: value to set

***

### <u>Example</u>:
```
LList* myList = init_LList(8);

setValue_any_LList(myList, 4, 42); //Sets the value of the 5th element (5 - 1 = 4) of the myList to 42 

setValue_any_LList(myList, 12, 107); //Does nothing since element 12 doesn't exist
```