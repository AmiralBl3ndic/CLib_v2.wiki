# `void pushback_LList(LList* myList, int value)`

## This function adds an element to the end of a linked list
***
## Warning
<b>This function adds a new element by allocating it, it changes the size of the LList and may cause the program to stop in case of bad allocation due to use of function <a href="https://github.com/AmiralBl3ndic/CLib_V2/wiki/void-check_alloc(void*-p)">`check_alloc()`</a>
***
### <u>Parameters</u>:
* <b>LList* myList</b>: pointer on any element (node) of the linked list
* <b>int value</b>: the value to add to the linked list
***
### <u>Example</u>:
```
LList* myList = init_LList(8); //last element id = 7
pushback_LList(myList, 42); //9 elements, last element id = 8, element 8 = 42
```