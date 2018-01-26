# Core Array Utilities
`blz-ospl\Packages\Core\ArrayUtil.blz`

### Array Length 
`array_length(arr)` - Returns the length of the array.

Example:
```
my_arr = [0, 1, 2, 3]
len = array_length(my_arr)
print("my_arr length: " + len)
```
Output:
```
my_arr length: 4
```

### Concatenate
`concatenate(arr_A, arr_B)` - Returns the resulting concatenation of the two parameter arrays.

Example:
```
my_arr_A = [0, 1, 2]
my_arr_B = [3, 4, 5]
my_arr_AB = concatenate(my_arr_A, my_arr_B)
print("my_arr_AB: " + my_arr_AB)
```
Output:
```
my_arr_AB: [0, 1, 2, 3, 4, 5]
```

### Contains
`contains?(arr, element)` - Returns true if the element is contained in the array and false otherwise.

Example:
```
my_arr = [1, 2]
print(contains?(arr, 1))
```
Output:
```
true
```

### Copy Array Contents
`copy(arr)` - Returns a new array with the contents of the parameter array.

Example:
```
my_arr = [0, 1, 2]
my_arr_copy = copy(my_arr)
print(my_arr_copy)
```
Output:
```
[0, 1, 2]
```

### Reverse Array Order
`reverse(arr)` - Reverses the order of elements in the array.

Example:
```
my_arr = [0, 1, 2, 3]
my_arr = reverse(my_arr)
print(my_arr)
```
Output:
```
[3, 2, 1, 0]
```

###
