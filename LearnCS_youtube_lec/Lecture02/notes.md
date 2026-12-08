# Memory allocation

Let´s take a look at this kernal

```cpp
__global__void fun(int *a){
    a[threadIdx.x] = threadIdx.x * threadIdx.x;
}
```

This kernal computes the square of the numbers and store in the paramerter `a`. The argument of kernal `int *a` is a declaration that `a` is a pointer.

## Small Introduction to the pointers in C++

A pointer is a arrow to a memory adderess and we define it like

```cpp
int *a; //defines a integer pointer 
```

Now we have a pointer `a` which we can point to anywhere. Let's define another `int`

```cpp
int x = 5;
```
To point our pointer `a` to the integer `x` we need to get memory aderress of it first. We do that using `&`.

```cpp
a = &x;
```

Now `a` has the adderess of the `x` we could have done it in single line after the declaration of `x`.

```cpp
int *a = &x;
```

To get the value of out of the pointer we do this

```cpp
value_x = *a;
```

This is called dereferencing. 


Now we know that we are passing a pointer to the kernal. For an array `a[i]` is just simple derefernce of the ith memory location from the mermory where pointer in pointing to. Means:

```cpp
a[i] = *(a+i);
```

**Now let write the main fuction which will call the kernal**

```cpp
#define N 100

int main(){
    int a[N], *da;

    cudaMalloc(&da, N * sizeof(int));
    fun<<<1, N>>>(da);
    cudaMemcpy(a, da, N * sizeof(int)),
        cudaMemcpyDeviceToHost);
}
```

Few things:
- Before we can put a pointer in kernal we need to allocate the size of the memory that we want, which was done usine `cudaMalloc` function. In that `&da` is the starting adderess and than how much you want starting from `&da` which is the second argument `N * sizeof(int)`.
- After the kernal compute the result is still in the GPU memory we need to copy it from there to system or to host memory. Which was done using `cudaMemcpy(destination, source, bytes, direction)`

