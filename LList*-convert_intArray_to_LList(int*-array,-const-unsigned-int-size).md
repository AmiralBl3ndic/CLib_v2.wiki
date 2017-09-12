# `LList* convert_intArray_to_LList(int* array, const unsigned int size)`

## This function converts an array of integers into a LList

***

## Warning
<b> This function may cause the program to end in case of bad allocation </b>

***

### <u>Parameters</u>:
* <b>int* array</b>: array of integers to convert
* <b>const unsigned int size</b>: size of the integers array

### <u>Return values</u>:
Pointer on the first element of the generated LList

***

### <u>Example</u>:
```
LList* myList = NULL;
int* myArray = malloc(4 * sizeof(int));
check_alloc(myArray);

myArray[0] = 42;
myArray[1] = 69;
myArray[2] = 666;
myArray[3] = 1337;

myList = convert_intArray_to_LList(myArray, 4);
```
