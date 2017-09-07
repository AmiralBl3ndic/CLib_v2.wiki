# `void free_partialLList(LList* myList)`

## Frees a Linked List from the node given as parameter to the end of the LList
***
## Warning
<b>Using this function is not recommended and hazardous, it is not totally safe regarding memory freeing, better use <a href="">`free_LList(LList* myList)`</a></b>
***
### <u>Parameters</u>:
* <b>LList* myList</b>: pointer on the element (node) of the list from which to free
***
### <u>Example</u>:
```
LList* list = init_LList(8);

//Some code to set the list's active element to its 3rd

//Free list so that it only remains elements 1 and 2
free_partialLList(list);
```