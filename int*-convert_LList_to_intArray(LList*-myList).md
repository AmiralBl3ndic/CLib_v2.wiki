# `int* convert_LList_to_intArray(LList* myList)`

## This function converts a LList to an integers array

***

## Warning
<b> This function may cause the program to end due to use of `check_alloc()` function</b>

***

### <u>Parameters</u>:
* <b>LList* myList</b>: pointer on any element (node) of the LList to convert

### <u>Return values</u>:
Generated integers array

***

### <u>Example</u>:
```
LList* myList = init_LList(8);
int* array = NULL;

//Code to fill the LList

array = convert_LList_to_intArray(myList);
```
