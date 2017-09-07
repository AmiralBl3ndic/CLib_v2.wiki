# `int** new_2D_float_array(int dim1, int dim2)`

## This function allocates a 2 dimensionnal floats array
## You do not need to check the allocation of your pointer with this function
 ****
## Warning
**Using this function may cause the program to stop if a problem occurs with allocation, due to use of function <a href="https://github.com/AmiralBl3ndic/CLib_V2/wiki/void-check_alloc(void*-p)">`void check_alloc(void* p)`**</a>
***

### <u>Parameters:</u>
* <b>int dim1</b>: the number of sub-arrays
* <b>int dim2</b>: the size of sub-arrays

### <u>Return values:</u>
* pointer on two dimensionnal float array (`float**`)

***

### <u>Example:</u>
```
//Simple allocation, creates an array of 5 sub-arrays of 10 floats
float** myArray1 = new_2D_float_array(5, 10);
```