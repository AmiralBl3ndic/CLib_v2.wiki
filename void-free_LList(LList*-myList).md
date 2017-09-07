# `void free_LList(LList* myList)`

## This function frees the entire LList given as parameter
***
### <u>Parameters</u>:
* <b>LList* myList</b>: pointer on any element (node) of the LList to free
***
### <u>Example</u>:
```
LList* list = init_LList(8);

//Some code, which sets the active element to any element of list

free_LList(list);
```