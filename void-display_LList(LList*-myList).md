# `void display_LList(LList* myList)`

## This function displays the content of the whole given LList to `stdout`
## This function does not change the active element in the given LList

***

### <u>Parameters</u>:
* <b>LList* myList</b>: pointer on the active element (node) of the LList

***
### <u>Example</u>:
```
LList* myList = init_LList(8);

//Some code that fills the LList with values

display_LList(myList); //Displays the whole myList
```