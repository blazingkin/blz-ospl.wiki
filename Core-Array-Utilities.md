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

### Shuffle Array Contents
`shuffle(arr)` - Shuffles the contents of the array.

Example:
```
my_arr = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
my_arr = shuffle(my_arr)
new_arr = shuffle(my_arr)         # will be my_arr shuffled again.
print("my_arr: " + my_arr)
print("new_arr: " + new_arr)
```
Output:
```
my_arr: [9, 3, 2, 1, 0, 6, 5, 7, 4, 8]
new_arr: [1, 2, 9, 6, 8, 3, 7, 4, 0, 5]
```

### Slice
`slice(arr, start, end)` - Returns a slice of the array indexed from `start` to, but not including, `end`.

Example:
```
my_arr = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
new_arr_1 = slice(my_arr, 4, 8)                     # a sub-array
new_arr_2 = slice(my_arr, 0, array_length(my_arr))  # the entire array
new_arr_3 = slice(my_arr, 0, 0)                     # none of the array
print("new_arr_1: " + new_arr_1)
print("new_arr_2: " + new_arr_2)
print("new_arr_3: " + new_arr_3)
```
Output:
```
new_arr_1: [4, 5, 6, 7]
new_arr_2: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
new_arr_3: []
```

### Sort by Ascending Order
`sort(arr)` - Sorts the array in ascending order.

Example:
```
my_arr = [9, 3, 2, 1, 0, 6, 5, 7, 4, 8]
my_arr = sort(my_arr)
print(my_arr)
```
Output:
```
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```
