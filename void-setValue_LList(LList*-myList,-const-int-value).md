# `void setValue_LList(LList* myList, const int value)`

## This function modifies the value of the active element (node) of the LList
***
**This function was implemented to ease the use of the library**
***
### <u>Parameters</u>:
* <b>LList* myList</b>: pointer on the active element (node) of the LList
* <b>const int value</b>: value to set
***
### <u>Example</u>:
```
LList* myList = init_LList(8);

setValue_LList(myList, 42); //Sets the value of the first element of the list to 42
```