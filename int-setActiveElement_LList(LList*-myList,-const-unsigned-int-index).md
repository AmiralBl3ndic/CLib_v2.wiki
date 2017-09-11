# `int setActiveElement_LList(LList* myList, const unsigned int index)`

## This function sets the active element (node) of the given LList to the index specified

***

### <u>Parameters</u>:
* <b>LList* myList</b>: Pointer on any element of the LList
* <b>const unsigned int index</b>: index of the element to set active

### <u>Return values</u>:
* <b>`0`</b>: the specified index is not reachable, active element set to last element
* <b>`1`</b>: everything worked fine, active element set to element n° index

***

### <u>Example</u>:
```
LList* myList = init_LList(8);

setActiveElement_LList(myList, 4); //Returns 1, sets active element to the 5th
setActiveElement_LList(myList, 42); //Returns 0, sets active element to the 8th
```