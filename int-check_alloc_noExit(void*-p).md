# `int check_alloc_noExit(void* p)`

## This function checks if a given pointer is correctly allocated (if it does point on something that is not `0` or `NULL`)
## Contrary to <a href="https://github.com/AmiralBl3ndic/CLib_V2/wiki/void-check_alloc(void*-p)">`check_alloc(void* p)`</a>, this function will not cause the program to stop if the pointer is badly allocated

***
### <u>Parameters:</u>
* <b>void* p</b>: the pointer to check

### <u>Return values:</u>
* <b>`0`</b> if pointer is `NULL` or `0` (badly allocated)
* <b>`1`</b> if pointer is not `NULL` and not `0` (correctly allocated)

***

### <u>Example:</u>
```
int* myPointer = malloc(sizeof(int));
if (check_alloc_noExit(myPointer) == 0)
{
    //Code in case of bad allocation
}
```