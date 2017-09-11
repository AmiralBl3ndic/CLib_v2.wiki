# `int getValue_LList(const LList myList)`

## Returns the value of the given element of the LList

***

**This function was made in order to ease the access to the properties of the LList structure**

***

### <u>Parameters</u>:
* <b>const LList myList</b>: active element of the LList

### <u>Return value</u>:
Value of the active element of the LList

***

### <u>Example</u>:
```
LList* myList = init_LList(8);

myList->val = 42;

getValue_LList(*myList); //Returns 42
```