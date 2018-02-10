# Core String Functions
`blz-ospl\Packages\Core\StringUtil.blz`

These are some core string functions that are included in the Core package.

### Contains?
`contains?(substring)` - Checks if a string contains a substring

Example:
```
string = "hello"
print(string.contains?("he"))
print(string.contains?("hi"))
```

Output:
```
true
false
```

### Is Number?
`is_number?()` - Checks if a string is a number

Example:
```
print("123".is_number?())
print("123.123".is_number?())
print("hi!".is_number())
```

Output:
```
true
true
false
```