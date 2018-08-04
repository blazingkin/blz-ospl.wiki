This page is updated as of blz v2.6

The lists package aims to provide generic list constructors and helper methods


### Range
`range(end)` or `range(start, end)` - Returns an array of all integers in the range

Example:
```
print(range(10))
print(range(5, 10))
```

Output:
```
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
[5, 6, 7, 8, 9]
```

### Constructor Linked List
`LinkedList(element)` - Create a linked list with a single element

`LinkedList::add(element)` - Adds an item to the end of a linked list

`LinkedList::add_at_beginning(element)` - Returns a new list with an item added at the beginning (DOES NOT MUTATE!!)

`LinkedList::value` - The value of the first element in the linked list

`LinkedList::next` - The tail of the linked list (or nil if at the end of the list)

Example
```
list = LinkedList(1)
list.add(2)
list.add(3)
list = list.add_at_beginning("hi")
while list != {blz.nil}
    print(list.value)
    list = list.next
end
```

Output
```
hi
1
2
3
```