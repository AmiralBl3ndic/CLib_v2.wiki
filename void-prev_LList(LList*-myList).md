# `void prev_LList(LList* myList)`

## This function jumps to the previous element in the given linked list
***
### <u>Parameters</u>:
* <b>LList* myList</b>: pointer on the active element in the linked list
***
### <u>Example</u>:
```
LList* myList = init_LList(8);
//Active element = 0

next_LList(myList);
//Active element = 1

prev_LList(myList);
//Active element = 0
```