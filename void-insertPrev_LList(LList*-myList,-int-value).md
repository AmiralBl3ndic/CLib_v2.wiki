# `void insertPrev_LList(LList* myList, int value)`

## This function inserts a new element (node) in a linked list right before its active element
***
## Warning:
<b>This function allocates a new element. Due to use of function <a href="https://github.com/AmiralBl3ndic/CLib_V2/wiki/void-check_alloc(void*-p)">`check_alloc()`</a> the program may stop in case of bad memory allocation</b>
***
### <u>Parameters</u>:
* <b>LList* myList</b>: pointer on the active element (node) of the linked list
* <b>int value</b>: value to insert
***
### <u>Example</u>:
```
LList* myList = init_LList(8); //Size = 8
next_LList(myList);
myList->val = 42;

insertPrev_LList(myList, 1337); //Size = 9
prev_LList(myList);
myList->val; // = 1337
```