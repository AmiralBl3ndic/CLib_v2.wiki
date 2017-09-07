# `struct LList`
## Structure used for double linked lists
## Structure declared with a `typedef`, so you do not have to specify `struct LList` when declaring a new LList
***
### <u>Properties</u>:
* <b>int val</b>: the value of the element (node in the LList)
* <b>struct LList* next</b>: pointer on the next element (node) in the LList, `NULL` if last element
* <b>struct LList* prev</b>: pointer on the previous element (node) in the LList, `NULL` if first element
***
<b>We recommend you to use the functions provided with this structure to manipulate your LLists; see the documentation of the functions for more information</b>
***
```
struct LList
{
    int val;
    struct LList next;
    struct LList prev;
}
```